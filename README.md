# The Design Collection

業種・ムード・配色・書体・動きの強さといった要件から、1ページずつ設計・実装したランディングページの習作集です。

**サイト：** https://design-collection.pages.dev/

## 収録しているデザイン

| No. | タイトル | ジャンル | ムード |
| --- | --- | --- | --- |
| 001 | Atelier Verso | Creative Studio | Editorial / Refined |
| 002 | bloop! | Brand / D2C | Pop / Playful |
| 003 | ひなたの家 | Real Estate / Architecture | Warm / Reassuring |
| 004 | AFTERGLOW 2027 | Event / Festival | Dark Neon / Futuristic |
| 005 | UTSUROI | Beauty / Wellness | Minimal / Whitespace |
| 006 | AXIOM | AI / SaaS | Tech / Precise |
| 007 | OBORO | Luxury Ryokan / Hotel | Luxury / Serene |

## 使っている技術

| 分類 | 内容 |
| --- | --- |
| 各デザイン（LP） | 素の HTML / CSS / JavaScript。フレームワークなしで1ページずつ単体で動く |
| 動き | [GSAP](https://gsap.com/) 3.15 + ScrollTrigger（スクロール連動）、[Lenis](https://lenis.darkroom.engineering/) 1.3（なめらかなスクロール）。CDN（jsDelivr）からバージョン固定・SRI（改ざん検知）付きで読み込み |
| 表現 | WebGL シェーダー（004・006、ライブラリなしの自作）、Canvas 2D（002 の泡と紙吹雪）、インライン SVG、CSS アニメーション |
| 書体 | [Fontshare](https://www.fontshare.com/)（Satoshi・Zodiak・Cabinet Grotesk など）、[Google Fonts](https://fonts.google.com/)（Noto Sans JP・Zen Old Mincho・Shippori Mincho など）。和文と欧文はデザインごとに別々に選定 |
| 写真 | NanoBanana で生成し、WebP に変換（メタデータは除去） |
| 目次ページ | [Vite](https://vite.dev/) 6 + TypeScript 5。各デザインの情報（`meta.json`）を自動で集めて一覧化 |
| 公開 | Cloudflare Pages（静的ホスティング）。全ページ noindex、セキュリティヘッダー付き |
| 運用 | GitHub Actions で週1回の自動点検（表示・設定・ライブラリの更新と脆弱性・期限）。問題があれば Issue で通知 |

## 品質面で気をつけたこと

- デスクトップとスマートフォンの両方で崩れないレイアウト
- フォームの各状態（未入力・エラー・送信中・完了）とキーボード操作への対応
- 文字のコントラストと、44px 以上のタッチ領域
- 動きを減らす設定（`prefers-reduced-motion`）への対応と、画面外の WebGL・アニメーションの停止

## 架空であることについて

掲載しているブランド・店舗・人物・住所・電話番号・価格・レビューは、**すべて架空**です。実在の企業・団体とは関係ありません。
予約・登録・カートなどのフォームは見た目だけの試作で、入力内容はどこにも送信されません。

## お問い合わせ

掲載内容について、権利上の問題や気になる点があればお知らせください。確認のうえ、速やかに修正・削除します。

- [お問い合わせフォーム](https://forms.gle/5y8X3u1LzykGkArD6)（非公開・おすすめ）
- [GitHub Issues](https://github.com/asahi-0507/design-collection/issues/new/choose)（公開されます）

---

このリポジトリには説明のみを置いています。ソースコードは公開していません。
