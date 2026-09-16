# 会計事務所コーポレートサイト（1ファイル完結）

`hp/index.html` だけで動く、税理士・会計事務所向けのランディングページです。
ビルド不要・依存ライブラリなし（Webフォントのみ外部読み込み）。

## 構成

| セクション | id | 内容 |
|---|---|---|
| ヒーロー | `#top` | キャッチコピー＋実績カウンター |
| 選ばれる理由 | `#reason` | 3つの強み |
| サービス | `#service` | 6メニュー |
| クラウド会計 | `#cloud` | 導入メリット＋グラフ演出 |
| 料金プラン | `#price` | 3プラン（中央を推し） |
| ご相談の流れ | `#flow` | 4ステップ |
| よくあるご質問 | `#faq` | アコーディオン |
| 事務所概要 | `#about` | 概要表＋地図 |
| お問い合わせ | `#contact` | 入力フォーム |

## 公開前に差し替えるところ

1. **事務所名** … `小林会計事務所` / `KOBAYASHI ACCOUNTING` を全置換（ロゴの `K` も）
2. **連絡先** … 電話番号 `000-000-0000`、メール `info@example.com`、住所
3. **数値** … ヒーローの実績（`data-to` 属性）、料金プランの金額
4. **地図** … `#about` の iframe の `src` を Google マップの埋め込みURLに変更
5. **フォーム送信先** … 現在は `mailto:` で開く簡易実装。実運用では Formspree・Googleフォーム・
   自社CGI などのエンドポイントに差し替えてください（`<script>` 内の `location.href='mailto:...'` 部分）
6. **OGP画像** … `<meta property="og:image">` を追加すると SNS 共有時の見栄えが良くなります

## 公開方法（GitHub Pages）

リポジトリの Settings → Pages で `main` ブランチを公開すると
`https://<ユーザー名>.github.io/<リポジトリ名>/hp/` で閲覧できます。
独自ドメインを使う場合は Pages の Custom domain に設定してください。

## 実装メモ

- レスポンシブ：1000px / 820px / 680px でブレイク。820px以下でハンバーガーメニューと
  画面下固定の「電話／無料相談」ボタンを表示
- スクロール連動アニメーションは IntersectionObserver。`prefers-reduced-motion` に対応済み
- 構造化データ（JSON-LD / AccountingService）を head に埋め込み済み
