# pandapage

`pandashika1434.loc.cc` のトップページ。Cloudflare Worker `pandapage` に
静的アセット（`public/`）としてデプロイする。

## 更新のしかた（GitHub連携後）

1. `public/index.html` を編集する
2. GitHub に push する（main ブランチ）
3. Cloudflare Workers Builds が自動でデプロイする
4. https://pandashika1434.loc.cc/ を開いて反映を確認する

## 注意

- Worker 名は `wrangler.jsonc` の `"name": "pandapage"` のまま変えない。
  変えると別 Worker が作られて、カスタムドメイン
  （本体 / www / info）が付いた今の `pandapage` には反映されない。
- ルートが実コンテンツを返し続けることが Yunamo の維持条件なので、
  デプロイ後は必ずルートが開けるか確認する。
- トークンやパスワードはこのリポジトリに入れない。
