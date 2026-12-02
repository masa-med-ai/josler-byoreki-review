# J-OSLER 病歴要約 添削プラグイン（josler-byoreki-review）

日本内科学会 J-OSLER の病歴要約を『病歴要約 作成と評価の手引き』に準じて添削し、添削レポート（Markdown）と提出用の完成稿 Word（.docx）を作るプラグイン。Claude（claude.ai / デスクトップアプリ / Claude Code）と Codex（ChatGPT デスクトップアプリの Codex / Codex CLI）で使える。

導入ガイド（配布資料）：https://www.med-ai-lounge.com/okjd8gl53m

## できること

- **添削レポート**：手引きの評価6項目と絶対ルールにもとづき、①減点リスクの高い修正点、②「A4 2枚・紙面80%以上」を満たす加筆提案、③カルテで確認すべき要確認リストをまとめる。
- **完成稿 Word**：手引きの様式・文体（常体、「，．」、数値と単位の間に半角スペース等）で全面改稿し、`scripts/build_docx.js`（Node.js + docx）で .docx を出力する。
- **実データを創作しない**：不明な検査値・日付・用量は `【要確認：…】` として赤太字で空欄にする。

## インストール

### Claude（claude.ai / デスクトップアプリ）

左のサイドバーの「プラグイン」→「追加」→「マーケットプレイスを追加」→「リポジトリから追加」を選び、URL に次を入力して「同期」を押す。「追加したマーケットプレイスから」に出てくる「J-OSLER 病歴要約 添削」を追加する。

```
masa-med-ai/josler-byoreki-review
```

マーケットプレイスが使えない場合は、[導入ガイド](https://www.med-ai-lounge.com/okjd8gl53m)からプラグインの zip をダウンロードし、「プラグイン」→「追加」→「プラグインをアップロード」で入れる。

### Claude Code

```
/plugin install josler-byoreki-review --marketplace masa-med-ai/josler-byoreki-review
```

古い Claude Code では次の2段階。

```
/plugin marketplace add masa-med-ai/josler-byoreki-review
/plugin install josler-byoreki-review@josler-byoreki-review
```

### ChatGPT デスクトップアプリ

左端の「プラグイン」アイコン →「追加」→「マーケットプレイスを追加」で、ソースに `masa-med-ai/josler-byoreki-review` を入力して追加する。「個人用」タブに出てくる「J-OSLER 病歴要約 添削」の右の「＋」を押してインストールする。

### Codex CLI

```
codex plugin marketplace add masa-med-ai/josler-byoreki-review
codex plugin add josler-byoreki-review@josler-byoreki-review
```


## 使い方

病歴要約の PDF / Word / テキスト / スクリーンショットを渡して「病歴要約を添削して」「二次評価に通る形にして」「文量を増やして」と依頼する。

- 患者を特定できる情報（氏名・イニシャル・生年月日・ID・実在の施設名など）は、入力する前に取り除くこと。所属施設の規程も確認すること。
- 出力は下書き。【要確認】の箇所をカルテで埋め、J-OSLER で PDF 出力して紙面を確認すること。

## 構成

```
.claude-plugin/plugin.json        Claude 用マニフェスト
.claude-plugin/marketplace.json   Claude 用マーケットプレイス
.codex-plugin/plugin.json         Codex 用マニフェスト
.agents/plugins/marketplace.json  Codex 用マーケットプレイス
skills/josler-byoreki-review/     スキル本体（SKILL.md, reference/, scripts/）
```

## ライセンス

Proprietary。日本内科学会の手引きに準拠した参照資料（`skills/josler-byoreki-review/reference/tebiki.md`）を同梱するため、個人の学習・作成支援の範囲で使うこと。日本内科学会および J-OSLER とは関係のない、個人が作成したツールである。
