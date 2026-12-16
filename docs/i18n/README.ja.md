<p align="center"><img src="../assets/noema.svg" width="76" height="76" alt="Noema logo"></p>

<h1 align="center">Noema TUI</h1>

<p align="center"><strong>NOEMA</strong> &nbsp;·&nbsp; Nested, Ontology-guided Engineering Methods Architecture</p>
<p align="center"><samp>明示的なエンジニアリングプロセス</samp></p>
<p align="center"><a href="https://github.com/blentry/noema/blob/main/docs/i18n/README.ja.md">コア</a> &nbsp; / &nbsp; <a href="https://github.com/blentry/noema-components/blob/main/docs/i18n/README.ja.md">コンポーネント</a> &nbsp; / &nbsp; <strong>ターミナルビューア</strong></p>

<p align="center">
  <a href="../../README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文</a> · <strong>日本語</strong> · <a href="README.ko.md">한국어</a><br>
  <a href="README.es.md">Español</a> · <a href="README.fr.md">Français</a> · <a href="README.de.md">Deutsch</a> · <a href="README.pt-BR.md">Português</a> · <a href="README.ru.md">Русский</a>
</p>

---

**明示的なエンジニアリング作業と証拠を端末で表示する。**

このリポジトリは端末ビューアーの設計契約を定めます。インストール可能なアプリケーションはありません。プロセスの実行と記録の確認には Noema コアを使えます。

選択済みルート、リビジョン、型と接続、実際の呼び出し、質問、成果物、検証、再利用元を表示します。実行、保存、復旧、証拠の評価はコアが担当します。

質問の目的は `choice`、`fact`、`assumption`、`evidence` で区別します。プロセス状態、主張の判定、受入結果を個別に示し、元イベント、条件、矛盾、完全な SHA-256 参照を保持します。

入口は `open_project`、`discover`、`advance`、`inspect`、`operate` の5つです。`advance` の `action` は `start`、`resume`、`revise`、`mode` は `preview` または `run` です。プレビューでは科学計算を実行しません。

`operate` の `inspect_lead` は選んだ出所を読み取り、`select_lead` は用途を `reference`、`method`、`evidence` から明示して取り込みます。`recheck` は科学計算を実行せずに記録済み証拠を再評価します。出所と条件は保持されます。受信側プロジェクトの主張には、その主張に適用できる評価が別途必要です。

ローカルの SQLite 台帳に実行、イベント、質問、判定を保存し、バイト列を SHA-256 で識別します。純粋計算は契約・入力・コード・環境が完全に一致する場合に再利用できます。読み取りと外部操作は新たに実行します。物理的な材料の状態とシミュレーションの出所は別々に扱います。

## 関連文書

[English](../../README.md) · [Design](../design.md) · [Core interfaces](https://github.com/blentry/noema/blob/main/docs/architecture/local-interfaces.md) · [Evidence](https://github.com/blentry/noema/blob/main/docs/architecture/evidence-and-assessment.md)
