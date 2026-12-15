# C-REC

スクリムの戦績・予定・募集をチームで記録するWebアプリ（スマホのホーム画面に追加して使えます）。

- 画面：`index.html`（1ファイル）
- 接続先：`config.js`（Supabaseの公開用キーのみ。秘密のキーは置かない）
- データ：Supabase（チーム・メンバー・戦績・募集・リクエスト・トークルーム）
- 使っているライブラリ：`vendor/supabase.js`（@supabase/supabase-js 2.119.2）
