# DocDD

[![Block Puzzle tests](https://github.com/Akihiko-Fuji/DocDD/actions/workflows/block-puzzle-tests.yml/badge.svg)](https://github.com/Akihiko-Fuji/DocDD/actions/workflows/block-puzzle-tests.yml)
[![Results Record DB tests](https://github.com/Akihiko-Fuji/DocDD/actions/workflows/results-record-db-tests.yml/badge.svg)](https://github.com/Akihiko-Fuji/DocDD/actions/workflows/results-record-db-tests.yml)
[![Repository quality](https://github.com/Akihiko-Fuji/DocDD/actions/workflows/repository-quality.yml/badge.svg)](https://github.com/Akihiko-Fuji/DocDD/actions/workflows/repository-quality.yml)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](./LICENSE)

## DocDD とは何か

**DocDD**（Document-Driven Development／ドキュメント駆動開発・文書駆動開発）は、文書をシステム開発の起点とし、設計や実装の判断に使う開発アプローチです。対象とする文書や進め方は実践者によって異なります。

このリポジトリでは、ソフトウェア開発を本業としない人が、業務の知識を生かしてAIとシステムを作る方法を、二つの教材で紹介します。現場を知る人なら、プログラムを書き始める前に「この数字を見て、誰が何を決めるのか」を説明できます。その説明と判断の根拠は、担当者が替わったときや、別の工程に同じ仕組みを導入するときにも役立ちます。

SDD（Spec-Driven Development／仕様駆動開発）では、仕様を基に実装と検証を進めます。ここで扱うDocDDでは、仕様が決まる前の調査や試行、運用で分かったことも次の開発に生かします。合意した仕様を実装に移す段階で、SDDを組み合わせることもできます。

## 目的に合わせて読む

| 知りたいこと | 解説 |
|---|---|
| 現場の言葉から始めて、どこまで厳密な仕様を作ればよいか | [DocDDの設計思想](./docdd_design_philosophy.md) |
| 一つの課題をどう記録し、AIに実装を依頼して、現場で確かめるか | [DocDDの実践解説](./docs/docdd_practice.md) |
| テストが通っても、人が判断すべきことは何か。改修を重ねても品質をどう保つか | [品質と人の役割](./docdd_quality_and_human_role.md) |

## 教材の選び方

初めての方は、[教材の読み方](./START_HERE.md)で全体を見渡せます。ブラウザでの閲覧は10〜30分、Windowsで初めて主教材を動かす準備は1〜3時間が学習計画上の目安です。実測値ではなく、PythonやPostgreSQLの導入、PCの権限、コマンド操作への慣れで変わります。

### 主教材　製造実績の可視化

[実績記録DB](./results_record_db/README.md)では、設備や工程ごとに形式の異なるログを共通の形式にそろえ、PostgreSQLに取り込んで、Streamlitで業務の指標（KPI）を表示します。現場とシステム担当者が、次の三つをどのように取り決めるかに注目してください。

| 問い | 教材で確認すること |
|---|---|
| 何を正しいデータとみなすか | 入力形式、重複判定、取り込めない行の条件（データコントラクト） |
| どこまでできれば完成か | サンプルデータから想定した台数が画面に表示されるか（受入条件） |
| 誰がどう運用するか | 取り込めなかった行を担当者が確認し、修正して再投入する手順 |

[ヒートマップの改善事例](./results_record_db/docs/kpi1_heatmap_change_plan.md)では、絞り込み結果が0件のときにも時間帯ごとに0台を返すようにした修正を、変更前後の挙動とテストから追えます。

### 補助教材　落下ブロック

[ブロックパズル](./Block_Puzzle_DocDD/readme.md)では、ルールを一つ変えたときに、どの文書や試験に影響するかを追えます。[文書地図](./Block_Puzzle_DocDD/docs/00_overview/00_document_map.md)で全体の構成をつかみ、[T-Spinの採用記録](./Block_Puzzle_DocDD/docs/06_records/64_change_case_tspin_adoption.md)で要求・仕様・設計・試験の対応を確認できます。

## 教材を手元で試す

閲覧、ダウンロード、ローカル実行、自動テストは、原則として有料の開発ソフトウェアを購入せずに試せます。

- **読む・入手する**　GitHubアカウントがなくても、ブラウザで閲覧し、「Code」→「Download ZIP」で取得できます。変更履歴を管理したい場合は、無料アカウントでForkできます。
- **動かす**　Pythonと各教材のライブラリを使います。主教材の通常の自動テストはSQLiteで実行でき、画面表示にはPostgreSQLが必要です。
- **改変する**　元の教材を手元に残し、コピーで画面表示や入力チェックなど、結果を見分けやすい変更を一つ試してみてください。教材の作成時は、非IT技術者が文書で変更を伝える過程を実演するため、作者がプログラム本体を直接修正せず、文書を基にAIに修正を依頼しました。

AIを使った改変には、教材で取り上げるCodexのほか、Claude Codeなども使えます。Codexの無料枠の利用量や対象機能は変わるため、利用時点の[料金案内](https://learn.chatgpt.com/docs/pricing)をご確認ください。

## 動作確認

各教材は独立して実行できます。両方の自動テストを続けて実行する場合は、リポジトリのルートから次のコマンドを使います。

```bash
# ブロックパズル
cd Block_Puzzle_DocDD
python -m pip install -r requirements.txt
python -m pytest tests/DocDD_coding src/DocDD_coding/test_tspin_lock_integration.py -q

# 実績記録DB
cd ../results_record_db
python -m pip install -r requirements.txt
python -m pytest -q
```

- ブロックパズルの実行: [`Block_Puzzle_DocDD/quickstart.md`](./Block_Puzzle_DocDD/quickstart.md)
- 実績記録DBの実行: [`results_record_db/quickstart.md`](./results_record_db/quickstart.md)
- Windows環境の準備: [`results_record_db/WINDOWS_SETUP.md`](./results_record_db/WINDOWS_SETUP.md)
- [ローカルのPostgreSQL設定](./results_record_db/results_record_db_LOCAL_POSTGRESQL_SETUP.md)

## セミナーと参考資料

このリポジトリは、セミナー「AIを用いたコード開発：仕様の粒度が成果物を決める」の教材・資料集です。第2回21世紀ITCクラブ ITCスキルアップ・セミナーと、中小企業診断士協会 生産革新フォーラム（MIF研究会）向けに構成しました。[ITCスキルアップ・セミナー](https://21itc.net/seminar/20260725)・[生産革新フォーラム](https://www.rmc-chuo.jp/master/2026043002)

[セミナー資料](./seminars/)には、講演の台本と、AIへの作業指示、本番運用、性能、引継ぎなどに関する質疑応答を収録しています。

### DocDDの実践事例と関連手法

文書を中心に開発を進める考え方は、生成AIの登場以前からあります。文書をコードと同じように版管理するDocs as Codeも、その実践に使える手法です。

- [Doc Driven Development — Ryan Vice](https://docdd.ai/)
- [A year of documentation-driven development — Canonical](https://canonical.com/blog/a-year-of-documentation-driven-development)
- [AI×DocDDで変わるアジャイル開発とチームカルチャー — アトラエ](https://zenn.dev/atrae/articles/ai-docdd-agile-team-culture)
- [Docs as Code — Write the Docs](https://www.writethedocs.org/guide/docs-as-code/)
- [Spec-Driven Development — GitHub Spec Kit](https://github.com/github/spec-kit#spec-driven-development)

## 公開範囲と注意事項

- `results_record_db/sample_data/` は教材用に生成した架空データであり、実在する人物・受注・生産実績を表しません。
- `results_pass` はローカル教材環境だけで使うデモ用パスワードです。共有環境や本番環境では使用しないでください。
- 本リポジトリは教育用サンプルです。可用性、認証、監査、バックアップ等を追加せずに業務本番へ転用することは想定していません。
- 落下ブロック教材は特定の商用ゲーム製品と提携・承認関係にありません。名称や商標は各権利者に帰属します。

## 質問・連絡・コントリビューション

- 教材への質問、不具合、改善提案：[discussions](https://github.com/Akihiko-Fuji/DocDD/discussions/28)
- 改善提案・変更手順：[`CONTRIBUTING.md`](./CONTRIBUTING.md)
- 脆弱性の連絡方針：[`SECURITY.md`](./SECURITY.md)
- 画像資産の取り扱い: [`Block_Puzzle_DocDD/ASSETS.md`](./Block_Puzzle_DocDD/ASSETS.md)
- このリポジトリの作者に関する情報・その他の制作物：[Akihiko-Fujiのプロフィール](https://github.com/Akihiko-Fuji)

## ライセンス

コードと文書は、特記がない限り [Apache License 2.0](./LICENSE) の条件で公開しています。第三者の商標・製品名に対してライセンスを付与するものではありません。
