# 美容クリニック LP 制作サンプル

美容クリニックの「小顔・輪郭形成」に特化した、実戦形式のランディングページ・サンプルです。
デザインからコーディング、構造化データの実装まで一貫して制作しています。

**ターゲット:** 小顔・輪郭形成に関心のある女性ユーザー  
**目標CV:** 無料カウンセリング予約
**デザイン:** 「信頼」「洗練」をキーワードに、余白を活かしたモダンなデザイン。

## 技術スタック

| 項目 | 内容 |
|------|------|
| CSS フレームワーク | Tailwind CSS（Play CDN） |
| フォント | Google Fonts — Noto Sans JP, Yu Mincho |
| JavaScript | バニラJS（外部ライブラリなし） |

## ディレクトリ構成

├── index.html        # メインファイル
├── images/           # 画像群
└── README.md

## LP セクション構成

| セクション ID | 内容 |
|--------------|------|
| `#hero` | FV（ファーストビュー）・メインコピー・CTA |
| `#case-study` | Before/After 症例 |
| `#anxiety` | ユーザーの悩み訴求 |
| `#promises` | クリニックの特徴・強み |
| `#feature-01` | 施術1（脂肪溶解注射） |
| `#feature-02` | 施術2（エラボトックス） |
| `#feature-03` | 施術3（プレミアム小顔） |
| `#doctors` | 医師紹介 |
| `#menu` | 料金メニュー |
| `#how-to-choose` | クリニック選びの基準 |
| `#support` | アフターケア・サポート |
| `#privacy` | プライバシー配慮 |
| `#final-cta` | 申込 CTA |
| `#flow` | 施術フロー |
| `#access` | アクセス（新宿院・広島院・長崎院） |
| `#final-push` | 最終訴求バナー |
| `#risks` | リスク・副作用説明 |
| `#compliance` | 広告コンプライアンス表記 |

## 実装済み機能

- **固定ヘッダー** — SP(40px) / PC(56px) 対応
- **ページ内スムーズスクロール** — 固定ヘッダー分のオフセット動的計算
- **ページトップへ戻るボタン** — スクロール 300px でフェードイン、SP は追従 CTA と重ならない位置調整
- **Before/After タブ切り替え** — バニラJS + `data-tab` 属性（Alpine.js 非使用）
- **SP 追従 CTA バー** — 画面下部固定
- **SEO メタ情報** — title / description / keywords / robots / theme-color
- **OGP** — og:image (1200×630) / Twitter Card
- **構造化データ（JSON-LD）** — MedicalOrganization / MedicalClinic × 3 / MedicalProcedure × 3 / WebPage / BreadcrumbList

## サンプルとしての仕様
- `<link rel="canonical" href="">` はURLを入れていません
- `og:url` / `og:image` はURLを入れていません
- JSON-LD の `WebPage.url` はURLを入れていません
- `meta robots` は `noindex, nofollow` として検索避けしています
- Google Search Console には登録していません
- sitemap.xml / robots.txt などは作成していません
- 古い閲覧環境での表示も考慮し、画像はpngで統一しています。要件に応じてwebpに差し替え可能です。本サンプルでは/imagesにはpngと同じ画像のwebpを格納しています。

## お仕事のご相談
2026/4の時点ではクラウドワークスからのみ受注を行なっています。
制作のご依頼やご相談は、クラウドワークスのプロフィールページ内「メッセージを送る」よりお気軽にお問い合わせください。

[CrowdWorks プロフィール]
https://crowdworks.jp/public/employees/635249

### 修正対応について
修正は2回まで無料です。3回目からは内容に応じてご相談させてください。納品後の微調整については柔軟に対応させて頂きます。お気軽にご相談ください。

### 納期・連絡」について
メッセージは原則24時間以内に返信いたします。

### 著作権譲渡と実績公開について
納品物に関する著作権は、報酬のお支払い完了をもって全面的に譲渡いたします。二次利用や文言の修正もご自由に行っていただけます。
原則として著作権は譲渡しますが、私のポートフォリオサイトへの掲載のみ、ご了承いただけますと幸いです（NGな場合はお申し付けください）

