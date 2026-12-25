# 芸人人生

お笑い芸人の人生を体験するブラウザゲーム。

- `public/index.html`:ゲーム本体(1ファイル)
- `wrangler.jsonc`:Cloudflare Workers の設定

`main` に push すると Cloudflare が自動で公開し直す。サーバー機能はなく、セーブはブラウザの localStorage に残る。
