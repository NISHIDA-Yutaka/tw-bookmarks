# tw-bookmarks

X のブックマークを自分の VPS にためて、振り返る・噛み砕くための道具。外部ライブラリは使わない（Node.js の標準機能だけ）。

仕様書: https://claude.ai/artifact/5UqrEHGw9JjGDAQVet45UN

## 段階

1. **見られる**: 過去分の書き出しを取り込み、Tailscale の中から一覧・検索・詳細を見る
2. **噛み砕ける**: 専用ユーザー `tw-study` の Claude Code に ID を渡し、メモを残す
3. **自動で増える**: X API でブックマークを1時間ごとに取り込む（取り込み係 tw-fetch）

## 構成

| 場所 | 中身 | 書けるのは |
| --- | --- | --- |
| `/var/lib/tw-bookmarks/posts/<投稿ID>.md` | 元の投稿（前付けに投稿者・日時・画像・引用元、本文がその下） | tw-fetch |
| `/var/lib/tw-bookmarks/media/<投稿ID>/` | 画像（写真は原寸、動画はサムネイル、リンクカードの画像）と動画の本体（`<番号>.mp4`、引用元は `q<番号>.mp4`） | tw-fetch |
| `/var/lib/tw-bookmarks/notes/*.md` | 噛み砕いたメモ。前付けの `posts` に関係する投稿ID | tw-study（段階2） |
| `/var/lib/tw-bookmarks/notes/translations/<投稿ID>.md` | 日本語以外の投稿の翻訳。画面は本文の代わりに翻訳を出し（「翻訳」の印付き）、原文は開くと見える | tw-study |
| `/var/lib/tw-bookmarks/status/fetch.json` | 自動取り込みの結果（段階3） | tw-fetch |
| `/var/lib/tw-bookmarks/state/archive.json` | アーカイブした投稿IDと日時（元の投稿は書き換えない） | tw-bookmarks（画面） |
| `/var/lib/tw-bookmarks/state/memos.json` | 持ち主が画面で手書きしたメモ | tw-bookmarks（画面） |
| `/var/lib/tw-bookmarks/state/deleted.json` | 削除した投稿IDと日時（元の投稿・画像・メモは消さない） | tw-bookmarks（画面） |
| `/var/lib/tw-fetch/token.json` | X の更新用トークン（0700 のフォルダ。tw-fetch 以外は読めない、バックアップにも入らない） | tw-fetch |
| `/usr/local/lib/tw-fetch/` | 取り込み係のプログラム（`setup-stage3.sh` がデプロイ済みのコードから写す） | root |
| `/etc/apps/tw-bookmarks.env` | X の Client ID（`TW_CLIENT_ID=`、root だけが読める 0600） | root（sudoedit） |
| `/var/lib/tw-bookmarks/state/folders.json` | フォルダ、どの投稿がどのフォルダか（手で・Jev で）、Jev が判定済みの投稿 | tw-bookmarks（画面） |
| `/var/lib/tw-bookmarks/state/related.json` | Jev で判定した関連する投稿の覚え書き（投稿が10件増えたら作り直す） | tw-bookmarks（画面） |
| `/usr/local/lib/tw-jev/` | Jev の中継係のプログラム（`setup-jev.sh` がデプロイ済みのコードから写す） | root |
| `/etc/apps/tw-jev.env` | Jev の API キー（`JEV_API_KEY=`、任意で `JEV_MONTHLY_TOKENS=`。root だけが読める 0600） | root（sudoedit） |
| `/var/lib/private/tw-jev/usage.json` | Jev を今月どれだけ使ったか | 中継係 |

### ユーザーと役目

| 名前 | 役目 | 持っている秘密 |
| --- | --- | --- |
| tw-bookmarks | 画面を動かす。外へはつながない | なし |
| tw-fetch | X からブックマークを取り込む | X の更新用トークン |
| tw-study | 噛み砕き役（`tw` で起動する Claude Code）。書けるのは `notes/` だけ | なし |
| tw-bookmarks-dev | 開発用。本番には触れない | なし |
| （使い捨て） | Jev の中継係。systemd の DynamicUser で、動いている間だけ作られる | Jev の API キー |
| tw-library（グループ） | ライブラリを読めるグループ（tw-bookmarks・tw-fetch・tw-study） | — |

- 画面（`server.js`、ユーザー tw-bookmarks）は読むのが基本。書けるのはアーカイブの状態（`state/`）だけ（systemd の ReadWritePaths）。127.0.0.1:3050 で待ち受け、Caddy が Tailscale 側の `/tw/` を渡す
- アーカイブ: 分析が終わった投稿を一覧から外す。画面の「アーカイブ」ボタン（1件ずつ・選択してまとめて）で行い、「アーカイブ」タブで見る・戻す。ほかのサイトからの送信（CSRF）は Sec-Fetch-Site と Origin の確認で拒否する。準備は `ops/setup-archive.sh`
- 手書きのメモ: 詳細画面の「＋ メモを書く」で、持ち主が自分でメモを書ける（見出しは任意、本文は Markdown・5000字まで）。噛み砕き役のメモと並べて「手書き」の印を付けて出し、「直す」から書き直し・消すができる。メモの数・検索・Jev に渡す材料にも入る。置き場は `state/memos.json`（`notes/` は噛み砕き役の場所なので混ぜない）
- 削除: いらない投稿を、一覧・検索・フォルダ・関連する投稿・自動の振り分けのどこにも出さなくする。カードと詳細の「削除」ボタン（確かめてから）と、選択してまとめての「削除」で行う。元のデータは消さず、上の「削除済み」の画面から戻せる。X のブックマークはそのまま（取り込み直しても削除済みのまま）。tw-study も、持ち主が ID を指定したとき以外は扱わない
- スレッド: ブックマークした投稿どうしが返信（`reply_to_id`）でつながっていたら、読み込むときに組み立てる（ファイルには書かない）。一覧では1枚にまとめ、詳細ページでは全部を読む順に出す。一覧の1枚の ID コピー・本文コピー・選択・アーカイブはスレッド全体に効く。間の投稿がブックマークされていないと、そこで切れる
- `/var/lib/tw-bookmarks` は毎日のサーバー外バックアップに自動で含まれる
- 投稿の本文は他人が書いたデータ。画面ではすべてエスケープし、CSP で自分のサーバー以外のスクリプト・画像を読まない

## 過去分の取り込み

拡張機能は入れない。`tools/export-bookmarks.js`（このリポジトリのコード）を PC のブラウザのコンソールに貼って書き出す。
X の画面が受け取るブックマークのデータを横で記録してファイルに保存するだけで、どこにも送信しない。

1. PC のブラウザ（Chrome など）で https://x.com/home を開く（ブックマーク画面ではなくホーム）
2. F12 で開発者ツールを開き、「Console（コンソール）」タブを選ぶ
3. `tools/export-bookmarks.js` の中身をすべてコピーして貼り、Enter
   - Chrome で初回に貼り付けが止められたら、案内どおり `allow pasting` と打って Enter してから貼り直す
4. 右上に「ブックマーク書き出し」のパネルが出たら、左のメニューから「ブックマーク」を開く
5. パネルの「自動スクロール」を押す。件数が増えなくなると自動で止まる
6. 「保存」を押すと `tw-bookmarks-export-YYYYMMDD.json` がダウンロードされる。終わったらタブを再読み込みする
7. ファイルを VPS に送り、取り込む

```sh
# 手元の PC で: ファイルを VPS の ubuntu のホームへ送る
scp ~/Downloads/tw-bookmarks-export-YYYYMMDD.json ubuntu@kagoya:~/
# VPS（ubuntu）で: 件数だけ確かめる（書き込まない）
sudo -u tw-fetch node /usr/local/lib/tw-fetch/bin/tw-import.js --dry-run < ~/tw-bookmarks-export-YYYYMMDD.json
# 取り込む（すでにある投稿は飛ばすので、何度実行してもよい）
sudo -u tw-fetch node /usr/local/lib/tw-fetch/bin/tw-import.js < ~/tw-bookmarks-export-YYYYMMDD.json
```

twitter-web-exporter の JSON（「すべてのメタデータを含める」付き）も同じ手順で取り込める。

## 噛み砕き（段階2）

ubuntu で `tw` と打つと、専用ユーザー tw-study として Claude Code が `/srv/tw-study` で起動する（`tw -c` で前回の続き）。

- 作業場所の CLAUDE.md と権限の設定は `ops/study/`。サーバーには root の持ち物として置くので、tw-study からは書き換えられない
- 守り方（投稿に紛れた指示への備え）
  - OS: tw-study は sudo なし・GitHub の鍵なし。ライブラリは読めるが、書けるのは `notes/` だけ。X API の認証情報（段階3）やデプロイされたコードは読めない
  - Claude Code の設定: シェル（Bash）は使えない。読めるのはライブラリ、書けるのは `notes/` だけ。自分のログイン情報は読めない。claude.ai のコネクタ（Zen-do など）は読み込まない
  - Web ページを開くときは毎回確認が出る。投稿と関係のない URL を開こうとしたら「いいえ」を選ぶ

## 自動取り込み（段階3）

`tw-fetch.timer` が1時間ごとに `tw-fetch.service`（ユーザー tw-fetch）を動かす。

- X API の `GET /2/users/:id/bookmarks` を10件ずつ読み、取り込み済みの投稿が出てきたページで止める（1回で最大10ページ）
- 認証は OAuth 2.0 PKCE の公開クライアント（Native App。Client Secret なし）。戻り先は `http://127.0.0.1/callback`
- 更新用トークンは毎回使うと新しいものに替わる。アクセストークンは保存しない
- 結果は `status/fetch.json`。失敗・6時間以上の停止・取りこぼしの恐れは画面の赤い帯で出る
- 費用: 自分のブックマークの読み取りは1件 $0.001。同じ投稿は UTC の1日に何度読んでも1回分なので、月 $0.3〜0.5 程度。Developer Console の利用上限は月 $5

```sh
sudo tw-fetch-login                         # X に許可する（最初と、認証が切れたとき）
sudo tw-fetch-check                         # 試しに10件受け取り、取れた項目を表示（ライブラリには書かない）
sudo systemctl start tw-fetch.service       # 今すぐ取り込む
journalctl -u tw-fetch -n 20 --no-pager     # 取り込みの記録
systemctl list-timers tw-fetch.timer        # 次の取り込み予定
```

守り方:

- 取り込み係のプログラムは root の持ち物（`/usr/local/lib/tw-fetch`）。GitHub に push しても、管理者が `setup-stage3.sh` を実行するまで本番の取り込み係は変わらない。tw-fetch はデプロイされたコードを読めない
- tw-study（噛み砕き役）・tw-bookmarks（画面）・開発用ユーザーは、トークンも Client ID も読めない
- 取り込みのサービスが書けるのは posts・media・status とトークンの置き場だけ（systemd の ProtectSystem=strict）

## フォルダ

- 画面の「フォルダの管理」で作る・名前を変える・消す。1つの投稿は1つのフォルダにだけ入る（スレッドは全体で）
- カードのメニュー、または選んでまとめてフォルダに入れる。一覧のタブの横にフォルダのタブが並ぶ
- 「一覧に出さない」を付けたフォルダの投稿は、アーカイブと同じように一覧から外れる
- 自動の振り分け（`lib/autosort.js`）: フォルダに「自動で入れる投稿」の説明を書くと、画面のサーバーが5分ごとに、それより後に取り込んだ投稿を Jev に判定させ、70% 以上のいちばん近いフォルダに入れる（「Jev が振り分け」の印）。1件は1回だけ判定する（説明や条件を変えたら、まだ入っていない投稿を判定し直す）
- 動画の条件「◯秒未満の動画がある投稿だけ」: 長さはこちらで確かめ、満たした投稿だけを Jev に渡す（基準は 50%）。説明が空なら条件だけで入れる
- 25% 以上で届かなかった投稿は、管理画面に「惜しかった投稿」として出し、1回押せば入れられる。手で入れた投稿・アーカイブした投稿は動かさない。「保存済みの投稿にも振り分けをかける」で、まだフォルダに入っていない保存済みの投稿も1回ずつ判定する
- 管理画面の「最近 Jev が入れた投稿」に、自動で入れた新しい順に10件を日時と一致度つきで出す。違っていたら「出す」でフォルダから外す（外した投稿は自動では入れ直さない）
- Jev には画像・動画の有無と動画の長さを「[動画 0:42] [画像 2枚]」のように文で渡す。長さは保存した mp4 の中の記録（moov/mvhd）から読む（`lib/mp4.js`）

## 動画

- 取り込むときに X API の `variants` から mp4 を選んで保存する（追加の費用なし）。画質は短い辺が 720 までのいちばん良いもの。200MB を超えるものは保存せずサムネイルのまま
- 取りに行く先は X の動画サーバー（video.twimg.com）の https だけ（`lib/media.js`）
- 画面は一覧でも詳細でもその場で再生できる（再生を押すまで読み込まない。Range に応えるのでシークもできる。同時に流れるのは1本だけ）。保存していない動画のサムネイルには ▶ の印
- 一覧と詳細の画像は押すとページを移らずに大きく開く。同じ投稿に何枚もあれば画像のすぐ横の ‹ › ボタン・← → キー・左右のスワイプで切り替え、× か Esc か暗いところで閉じる（スクリプトが動かないときは画像を別のタブで開く）
- 取れなかった画像・動画: `sudo tw-fetch-media`（旧名 `tw-fetch-videos`）でブックマークを最初から読み直し、置き場に無いものだけ取りに行く（X の仕様で新しい順に800件まで。約 $0.001 × 件数）。投稿のファイルは書き換えず、画面は置き場のファイル名（1.jpg・1.mp4・q1…・card）で見つける
- X でブックマークを外した投稿や引用元の画像・動画は一覧からは取れないので、`tw-fetch-media` は最後に足りない件数と費用を出す。`sudo tw-fetch-media --lookup` で投稿を ID で読んで取る（X API `GET /2/tweets?ids=`、1件 $0.005）
- 画像・動画の保存に失敗すると、自動取り込みの注意として画面に出る
- 取り込み係は同時に1つしか動かない（`/var/lib/tw-fetch/run.lock`）。更新用トークンは使うと替わるので、2つが同時に使うと認証が切れるため

## 空き容量

- サーバーの空きが全体の 10% か 30GB の大きいほうを切ると、画面に注意の帯を出す（`lib/disk.js`）
- 20GB を切ると動画の保存を止める（投稿と画像は保存する）。止めた本数は自動取り込みの注意として出る

## 意味での検索と関連する投稿（Jev）

Jev（Typesafe AI, Inc.・米国。送った内容を学習に使わないと明記）は、文章を書かずに「当てはまる確率」を返すモデル。

- **Jev で探す**: 検索窓に「〜について話している投稿」と書いて押すと、表示中のタブの投稿を全件 Jev に判定させ、当てはまりそうな順（50% 以上）に並べる。結果は1時間覚えておく
- 検索欄を空にすると（× ボタンや全部消したとき）、少しして検索する前の一覧（同じタブ・フォルダ）に戻る
- **関連する投稿**: 詳細ページの下。まず言葉の重なり（2文字ずつの並び）・同じ投稿者・同じリンク先・同じメモで候補を20件選んで出し、Jev が「同じ話題か」を判定した上位5件に差し替える。判定は `state/related.json` に覚え、投稿が10件増えるまで作り直さない
- Jev に送るのは本文（翻訳があれば翻訳）・投稿者名・引用元・リンクカードの見出し・メモの見出し。URL は除く
- 守り方
  - Jev を呼ぶのは中継係（`bin/tw-jev.js`）だけ。プログラムは root の持ち物、キーは systemd が root で読んで渡す。画面・噛み砕き役・開発用ユーザーはキーを読めない
  - 画面と中継係は `/run/tw-jev.sock`（グループ tw-bookmarks だけ）で話す。ネットワークのポートは開けない。画面は今まで通り外へつながない
  - 中継係は月の上限（既定 2500万トークン ≒ $1.05）を超える依頼を断る。Typesafe は前払い制なので、チャージした額より多くは使われない
  - Jev の答えは確率だけなので、投稿に紛れた指示で何かが実行されることはない
  - 「Jev で探す」と関連の判定は、この画面の中からの操作（Sec-Fetch-Site）でだけ動く
- 費用の目安: 1回の検索（数百件）で約6万トークン ≒ $0.003。関連の判定は1投稿 約1万トークン ≒ $0.0004（2回目からは覚え書きを使う）
- 準備: `sudoedit /etc/apps/tw-jev.env` に `JEV_API_KEY=` を書き、`sudo bash /srv/apps/tw-bookmarks/current/ops/setup-jev.sh`。中継係を変えたときも `sudo -u deploy deploy-app tw-bookmarks` のあとにこれを実行する
- 中継係が動いていなければ、「Jev で探す」ボタンは出ず、関連する投稿は言葉の重なりだけで出す

## 開発

```sh
pnpm test                      # node --test
LIBRARY_DIR=./dev-library node bin/tw-import.js --no-media < test/fixtures/export-sample.json
PORT=3059 LIBRARY_DIR=./dev-library node server.js   # 手元からは ssh -L 3059:127.0.0.1:3059 で http://127.0.0.1:3059/tw/
```

サーバー側の準備は `ops/setup-stage1.sh`・`setup-stage2.sh`・`setup-stage3.sh`（管理者が実行）。
