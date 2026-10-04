# 🎱 Cue Note（オフライン版）

ビリヤード練習を記録するアプリ。タップでサクサク・スマホで使える。

**オフライン版**：データはこのブラウザ（端末）内だけに保存される。アカウント不要・サーバー不要。スマホ⇔PCの同期はなし、端末ごとに別データ。

## 機能
- 種別を大項目→小項目でタップ選択（基礎/出し/実戦/守備/ブレイク/メンタル）
- 各種目にプロ由来のワンポイントアドバイス
- タイマー（▶開始／■終了）または時間チップで記録
- 気づきメモ＋過去メモの自動表示
- 履歴：月カレンダー＋「気づき」一覧（種目フィルタ）
- ルーティン：手順を登録して順番に進行（出典付きおすすめ10個プリセット）
- AI評価用コピー（日次／月次）

## 技術構成
- Vanilla HTML/JS/CSS（フレームワークなし）
- localStorage に全データ保存（キー: `poollog_offline_v1`）
- PWA：マニフェスト＋Service Worker＋専用アイコン

## ローカル起動
```bash
python3 -m http.server 8700
open http://localhost:8700
```

## デプロイ
Cloudflare Pages にGitHubリポジトリを連携。ビルドコマンド不要、出力ディレクトリ `/`。

## ベース
[fileconcon/practice-log](https://github.com/fileconcon/practice-log) のSupabase接続をlocalStorage版に置き換えたフォーク。

## AI要約（直近90日）の設定

記録画面で種目を選ぶと出る「🧠 直近90日を要約」ボタンは、`functions/api/summarize.js`（Cloudflare Pages Function）経由でClaude APIを呼ぶ。
キーを設定するまでは自動で「端末内集計」に切り替わるので、設定しなくてもアプリは動く。

1. [console.anthropic.com](https://console.anthropic.com/) でAPIキーを発行し、**月額の利用上限（Spend limit）を先に設定**する（例: 5ドル）
2. Cloudflare Pages → このプロジェクト → Settings → Variables and Secrets → `ANTHROPIC_API_KEY` を **Secret** で追加（Production）
3. Deployments から再デプロイ（変数の追加・変更は再デプロイで反映）
4. 任意: `ANTHROPIC_MODEL` でモデルを変更（既定は `claude-haiku-4-5-20251001`）

送信されるのは選んだ種目の直近90日分のメモ（最大40件・1件300字まで）だけ。通信できない・8秒以内に返らない場合は端末内集計を表示する。
濫用対策の足切り（同一サイト以外のOrigin拒否・専用ヘッダ必須・入力サイズ上限）は入れているが、
URLを知っていれば直接叩けるので、**Anthropic側の利用上限が実質の安全装置**。気になる場合はCloudflareのRate limitingルールを `/api/summarize` に追加する。
