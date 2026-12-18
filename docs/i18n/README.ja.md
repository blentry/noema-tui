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

入口は `open_project`、`discover`、`advance`、`inspect`、`operate` の5つです。`advance` の `action` は `start`、`resume`、`revise`、`mode` は `preview` または `run` です。

`discover` は `offset` と `limit` で決定的な順序の簡潔な `components`、`leads` 配列を返し、ページ情報を `pages` に格納します。任意の `metadata.aliases` に多言語の検索語を指定できます。明示的に選択した定義は `inspect(component=ref, libraries=[...])` で全文、型付き IR、素材を確認できます。コンポーネント、実行、操作の検査は排他的です。 1ページは最大100件です。`match` は正規化した検索語、寄与した記述フィールド、順位、概念や関係の完全一致フィルターを示します。

`advance` は既定で簡潔な表示と完全な記録へのポインターを返します。小さなスカラー値はそのまま含められ、値を黙って切り詰めません。`detail=true` は完全な正規結果を返し、表示指定は冪等性のダイジェストに含みません。プレビューは実行時と同じ束縛・制御の意味論を使い、科学計算や回答、キャッシュ、材料状態の変更を行いません。不足する入力や選択、計算待ちの結果、エラーを区別します。選択された分岐が必要とする入力だけを消費し、明示的な不正値はエラーになります。`None` はスキーマ検証を受ける指定済みの値です。

型付きメソッドの対応は `{"inputs":{slot:offered},"outputs":{slot:offered}}` で指定し、同名補完後に完全な全単射である必要があります。単位やプロトコルの変換は推論しません。`extract` は既定の `invocation="root"` または記録された入れ子の呼び出しから実際に完了したフレームを選び、動的な選択と出所を再帰的に固定します。入力を開くと既定値とその出所を同時に除きます。 `open_methods` は入れ子の呼び出しを含む正確なローカルパスを使い、数値位置は受け付けません。

評価範囲はライフサイクル検証と同一ソースを使う通常コードのコスト監査です。有料モデルの研究は含まず、人や AI の効率向上を実証するものではありません。

`operate` の `inspect_lead` は選んだ出所を読み取り、`select_lead` は用途を `reference`、`method`、`evidence` から明示して取り込みます。`recheck` は科学計算を実行せずに記録済み証拠を再評価します。出所と条件は保持されます。受信側プロジェクトの主張には、その主張に適用できる評価が別途必要です。

ローカルの SQLite 台帳に実行、イベント、質問、判定を保存し、バイト列を SHA-256 で識別します。純粋計算は契約・入力・コード・環境が完全に一致する場合に再利用できます。読み取りと外部操作は新たに実行します。物理的な材料の状態とシミュレーションの出所は別々に扱います。

## 関連文書

[English](../../README.md) · [Design](../design.md) · [Core interfaces](https://github.com/blentry/noema/blob/main/docs/architecture/local-interfaces.md) · [Evidence](https://github.com/blentry/noema/blob/main/docs/architecture/evidence-and-assessment.md)
