# cue-note-offline — Claude 向けプロジェクト知識

ビリヤード練習の気づきを記録するPWAノート。**`cue-note`（Supabase 同期版）のフォークで、保存先を localStorage だけに置き換えた「端末完結版」**。アカウント不要・サーバー不要・スマホ⇔PC同期なし。俊光さん本人用。

## cue-note との差分（ここだけ押さえれば OK）

| 項目 | cue-note（本家） | cue-note-offline（ここ） |
|---|---|---|
| 保存先 | Supabase（`poollog` テーブル） | localStorage（キー `poollog_offline_v1`） |
| DBアクセス | 公式 `@supabase/supabase-js` | **自作の Supabase 互換ラッパー `from()`**（`index.html` 460行目付近） |
| 端末間同期 | あり | なし（端末ごとに別データ） |
| SW キャッシュ名 | `poollog-v1` | `poollog-offline-v1` |
| GitHub | `fileconcon/cue-note` | `fileconcon/cue-note-offline` |
| `functions/api/summarize.js` | あり（AI要約用） | あり（同内容。下記参照） |

**設計の肝**：Supabase互換の `db.from(T).select().eq().order()` 形式のクエリをアプリ本体がそのまま叩けるように、localStorage を裏に持つ最小ラッパーを被せている。本家のアプリロジックをほぼ無改修でオフライン化するためのトリック。**本家の変更を取り込むときはラッパーで対応できるか先に見る。**

## 構成（直下のみ・単一HTML）

- `index.html` — 約2,700〜2,800行。UI/ロジック/DBラッパーを全部ここに詰める単一ファイル
- `sw.js` — PWA用 Service Worker。同一オリジンはネット優先、失敗時キャッシュ。別オリジン（Googleフォント等）は素通し
- `manifest.webmanifest`, `icons/` — PWA用（`gen_icons.py` で生成可）
- `functions/api/summarize.js` — Cloudflare Pages Function（下記）
- `README.md` — 利用者向け。設計の中身まではここに書かない
- `_redirects` — Cloudflare Pages のリダイレクト。`.md` 系はトップに302（外に中身を出さない）

## functions/ がある理由（オフライン版なのに？）

**AI要約機能（直近90日のメモを Claude に要約させる）1本のためだけに置いている Cloudflare Pages Function**。
APIキーをHTMLに書かないための薄い中継層。`ANTHROPIC_API_KEY` が未設定だと 501 を返し、**アプリ側は自動で「端末内集計」に切り替わる**（README参照）。つまり：

- データ保存は完全にオフライン（localStorage のみ、サーバー送信なし）
- 「🧠 直近90日を要約」ボタンを押したときだけ、選んだ種目のメモ（最大60件・各400字まで）が Function 経由で Anthropic に飛ぶ
- Function を設定しなくても要約以外のアプリ機能は全部動く

濫用対策は Origin 制限＋独自ヘッダ `x-cue-note: 1` 必須＋入力サイズ上限。ただしURLを知っていれば直叩き可能なので、**Anthropic 側の月額 Spend limit を先に設定することが実質の安全装置**。

## 外部サービス

- **GitHub**: `git@github.com:fileconcon/cue-note-offline.git`（main に push）
- **Cloudflare Pages**: `main` を自動デプロイ。ビルドコマンド不要、出力ディレクトリ `/`
- **環境変数（Cloudflare Pages → Settings → Variables and Secrets）**
  - `ANTHROPIC_API_KEY`（Secret, Production）— 未設定なら要約ボタンはローカル集計にフォールバック
  - `ANTHROPIC_MODEL`（任意）— 既定は `claude-haiku-4-5-20251001`
  - 変数を変えたら**再デプロイしないと反映されない**
- **外部CDN**: Google Fonts（Oswald / DM Mono）だけ。Supabase JS は使わない

## 動作確認

```bash
cd ~/projects/cue-note-offline && python3 -m http.server 8700
# ブラウザで http://localhost:8700
```

AI要約まで通したいときは `wrangler pages dev .` でも可（Node必須・未検証時は README に従う）。

## 作業の決まりごと

- **単一HTML構成を維持**。ビルド・バンドラ・外部モジュール分割は入れない
- **データ形式は Supabase 版と互換を保つ**。行は `{id, created_at, type, date, data}` の形。`data` は jsonb 相当のオブジェクト。将来 Supabase版と相互にエクスポート/インポートする可能性があるので崩さない
- **`from()` ラッパーの `update`/`delete` は `.eq()`/`.in()` が呼ばれてから初めて実行される仕様**（`index.html` 472〜485行目コメント）。これを「即時実行」に変えると全行破壊する。触るときは必ずこの契約を守る
- **localStorage の容量上限は 5MB 程度**。長期運用で肥大化した場合の退避パス（JSONエクスポート）を増やしたくなるので、既存の `STORE_KEY` を破壊しない形で足す
- **名前・メモ等は `innerHTML` に直接入れない**（XSS）。本家で修正された7か所の `esc()` 対応はここにも反映済みのはずだが、追加時も同じく
- コミットメッセージは日本語の短い1行（例：`オフライン版: 要約501時のフォールバック表示を調整`）

## ハマりどころ

### Service Worker のキャッシュで「直したはずなのに直らない」
`sw.js` は同一オリジンを**ネット優先**にしているが、ローカルサーバーが落ちていると静かにキャッシュを返す。`?v=` クエリを変えても効かないことがある。対処：
- 更新が効かないときは DevTools → Application → Service Workers → Unregister＋Cache Storage の全削除
- もしくはブラウザのコンソールで：
  ```js
  for (const r of await navigator.serviceWorker.getRegistrations()) await r.unregister();
  for (const n of await caches.keys()) await caches.delete(n);
  ```
- 実機では一度アプリを完全終了して再起動

### AI要約が「設定していないのにエラー画面」になる
`ANTHROPIC_API_KEY` 未設定時は Function が 501 を返す仕様。**アプリ側は 501 を「未設定」と解釈して端末内集計に切り替える**ので、ここが壊れると見た目がバグに見える。要約ボタンを触るときは 501/502/403/400 の分岐を全部確認する。

### `from()` の update/delete の全行破壊
上に書いたとおり。`.eq()`/`.in()` を介さない update/delete は想定していない。本家 Supabase 版からコードを移植するときに `.eq()` を外すと全データが飛ぶ。

### localStorage が端末間で同期されない（これは仕様）
「スマホで取ったログが PC で見えない」はバグではなく設計。利用者に伝えるときは README の冒頭で明示している。将来同期を欲しくなったら cue-note（本家）側に移行する判断。

## 公開サイトから中身を見せない

- Cloudflare Pages はリポジトリをそのまま配信するので、`.md` は `公開URL/ファイル名` で読めてしまう
- `_redirects` で `/CLAUDE.md`, `/HANDOVER*`, `/README*` をトップに302リダイレクト
- **`.md` を追加するときは `_redirects` にも追記する**こと。`_redirects` は 301/302/303/307/308 しか返せないので 302 で統一

## Windows に移ったあとの注意

- `python3 -m http.server 8700` は Windows でも同じ。Python 未インストールなら `py -m http.server 8700`
- `gen_icons.py` は Pillow 必須（`pip install pillow`）。アイコンは生成済みなので通常は実行不要
- Service Worker を消す JS スニペットは OS 非依存
- Cloudflare Pages の環境変数は Web UI 側なので OS 影響なし
- 改行コードに注意（`.gitignore` に `*.html text eol=lf` 的な設定は無いので、Windows の自動CRLF変換で差分が出たら `git config core.autocrlf false` を検討）

## 未対応・要判断

- localStorage 容量が上限に近づいたときのエクスポート/インポート UI（現状は未実装）
- 本家 cue-note と互換を保ったまま双方向エクスポート（本家側の仕様変更を追随し続ける負担）
- AI要約の Rate limiting（現状は Anthropic 側の Spend limit だけが砦）
