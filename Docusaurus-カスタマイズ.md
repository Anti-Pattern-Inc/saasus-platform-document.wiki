はい、Docusaurusのフロントマターに関する情報をMarkdown形式でWikiにまとめることができます。以下にその内容を示します。

---

## Docusaurus ドキュメントのフロントマター

Docusaurusのドキュメントファイル（Markdownファイル）の**フロントマター (Front Matter)** は、ファイルの冒頭に記述するYAML形式のメタデータブロックです。これにより、個々のドキュメントページに関する様々な情報を設定し、Docusaurusの動作や表示を制御することができます。

フロントマターは、ファイルの先頭を `---` (ハイフン3つ) で囲んで記述します。

```markdown
---
key: value
another_key: another_value
list_key:
  - item1
  - item2
---

# ドキュメントの本文
```

### 主要なフロントマター

---

最もよく使われる、または設定が推奨されるフロントマターです。

* **`id`** (文字列, 任意だが推奨)
    * ドキュメントの一意な識別子です。サイドバーやリンクでこのIDが使われます。
    * **例:** `id: my-unique-doc-id`

* **`title`** (文字列, 必須)
    * ドキュメントのタイトルです。ページタイトル、サイドバー、ナビゲーションなどに表示されます。
    * **例:** `title: 私の素晴らしいドキュメント`

* **`description`** (文字列, 任意)
    * ドキュメントの簡単な説明です。SEOのための`<meta name="description">`タグに挿入されます。
    * **例:** `description: このドキュメントは、Docusaurusの基本的な使い方について説明しています。`

* **`slug`** (文字列, 任意)
    * ドキュメントのURLパスをカスタマイズします。ファイルパスから自動生成されるURLを、より短くSEOフレンドリーにできます。
    * **例:** `slug: /getting-started` (URLが `/docs/getting-started` などになる)

### ページ表示に関するフロントマター

---

ドキュメントページの見た目やSEOに関連する設定です。

* **`image`** (文字列, 任意)
    * ソーシャルメディアで共有された際に表示される画像のURLです（Open Graph/Twitter Cards）。
    * **例:** `image: /img/social-card.png`

* **`keywords`** (文字列または文字列の配列, 任意)
    * SEOのためのキーワードです。`<meta name="keywords">`タグに挿入されます。
    * **例:** `keywords: [docusaurus, ドキュメント, ドキュメンテーション]`

* **`hide_table_of_contents`** (真偽値, 任意)
    * ページの右側に表示される目次を非表示にするかどうかを制御します。デフォルトは `false` (表示)。
    * **例:** `hide_table_of_contents: true`

* **`hide_title`** (真偽値, 任意)
    * ページ上部に表示されるタイトルを非表示にするかどうかを制御します。デフォルトは `false` (表示)。
    * **例:** `hide_title: true`

### ページネーション（次へ/前へ）に関するフロントマター

---

ドキュメント間の移動リンクを制御します。

* **`pagination_next`** (文字列または `null`, 任意)
    * 「次へ」リンクの対象となるドキュメントのIDを指定します。`null` に設定するとリンクが無効になります。
    * **例:** `pagination_next: next-chapter`

* **`pagination_prev`** (文字列または `null`, 任意)
    * 「前へ」リンクの対象となるドキュメントのIDを指定します。`null` に設定するとリンクが無効になります。
    * **例:** `pagination_prev: previous-chapter`

* **`pagination_label`** (文字列, 任意)
    * ページネーションリンクに表示されるラベルをカスタマイズします。
    * **例:** `pagination_label: 次のステップへ`

### ドキュメントのメタ情報

---

ドキュメント自体の追加情報や編集に関する設定です。

* **`last_update`** (オブジェクト, 任意)
    * 手動で最終更新日と更新者情報を設定します。通常はGitから自動取得されます。
    * **形式:**
        ```yaml
        last_update:
          date: '2023-01-01'
          author: 'John Doe'
        ```

* **`edit_url`** (文字列または `null`, 任意)
    * ページの編集リンクをカスタマイズまたは無効化します。
    * **例:** `edit_url: https://github.com/my-repo/edit/main/docs/my-doc.md`
    * 無効化: `edit_url: null`

### サイドバーに関するフロントマター

---

サイドバーでの表示や順序を制御します。

* **`sidebar_label`** (文字列, 任意)
    * サイドバーに表示されるドキュメントのラベルをカスタマイズします。デフォルトは `title` と同じです。
    * **例:** `sidebar_label: 始め方`

* **`sidebar_position`** (数値, 任意)
    * サイドバー内の表示順序を制御します。数値が小さいほど上に表示されます。
    * **例:** `sidebar_position: 1`

### 例

---

これらのフロントマターを組み合わせた例です。

```markdown
---
id: getting-started
title: はじめに
description: Docusaurusプロジェクトを開始するためのガイドです。
slug: /start
image: /img/tutorial-card.png
keywords: [docusaurus, チュートリアル, セットアップ]
hide_table_of_contents: false
pagination_next: installation
pagination_prev: null # 最初のページなので「前へ」はなし
sidebar_label: 始め方
sidebar_position: 1
---

# Docusaurusではじめよう！

このページでは、Docusaurusプロジェクトをセットアップする手順を説明します。
```

---

Docusaurusのフロントマターを適切に利用することで、各ドキュメントページを細かく制御し、サイトの利便性やSEOを向上させることができます。

他に必要な情報や、特定のフロントマターについて詳しく知りたいことはありますか？