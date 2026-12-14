<p align="center"><img src="../../docs/assets/noema.svg" width="76" height="76" alt=""></p>

<h1 align="center">Noema TUI</h1>

<p align="center"><strong>NOEMA</strong> &nbsp;·&nbsp; Nested, Ontology-guided Engineering Methods Architecture</p>
<p align="center"><samp>設計段階</samp></p>
<p align="center"><a href="https://github.com/blentry/noema/blob/main/docs/i18n/README.ja.md">コア</a> &nbsp; / &nbsp; <a href="https://github.com/blentry/noema-components/blob/main/docs/i18n/README.ja.md">コンポーネント</a> &nbsp; / &nbsp; <strong>ターミナルビューア</strong></p>

<p align="center">
  <a href="../../README.md">English</a> · <a href="../../docs/i18n/README.zh-CN.md">简体中文</a> · <a href="../../docs/i18n/README.zh-TW.md">繁體中文</a> · <strong>日本語</strong> · <a href="../../docs/i18n/README.ko.md">한국어</a><br>
  <a href="../../docs/i18n/README.es.md">Español</a> · <a href="../../docs/i18n/README.fr.md">Français</a> · <a href="../../docs/i18n/README.de.md">Deutsch</a> · <a href="../../docs/i18n/README.pt-BR.md">Português</a> · <a href="../../docs/i18n/README.ru.md">Русский</a>
</p>

---

**工学上の問いに対する答えがどう導かれたかをターミナルでたどります。**

設計中のビューアでは、一つの問いについて、当初の目標から変更、実行、個々の検査までを追跡できます。エンジニアは Codex で判断を下し、ビューアは同じプロジェクトの記録を読み取ります。

> [!NOTE]
> このリポジトリには設計とインターフェースの説明があります。インストール可能なターミナルアプリはまだありません。今すぐ Noema を使うには、コアから始めてください。 [クイックスタート](https://github.com/blentry/noema/blob/main/docs/i18n/README.ja.md)

## ターミナルで見る処理記録

この画面案は料金単価の訂正例を示しています。二つの電力時系列は以前のシミュレーションの結果で、今回計算し直したのは料金だけです。 [蓄電の有無による比較](https://github.com/blentry/noema-components/tree/main/authoring/earth/storage-economic-comparison/)

```text
noema  /  訂正後の料金単価

  正味の電力量料金
    蓄電あり    51.25
    蓄電なし    51.00
    削減額      −0.25

  completed    accepted = true
  reused = 2   work = 1
```

計算結果は検査に合格しました。訂正後の単価でも、蓄電ありの料金が約 0.25 高くなります。この結論は、指定された電力時系列と単価の範囲に限られます。

## 表示項目と参照元

| 表示項目 | 参照元 |
| --- | --- |
| プロジェクトと未解決の問い | `open-project` · `inspect(task=...)` |
| 変更と再利用 | `base` · `changes` · `work` · `reused` |
| 手法と過去の結果 | `discover` · `history` · `explore` |
| 固定の選択肢と調整可能な選択肢 | `study.rows` · `shared` · `per_scenario` · `adjustable` |
| 計画と入力の割り当て | `positionRecord` · `stageInput` · `inputValues` |
| 活動と主張を裏付ける根拠 | `decisionRecord` · `returnedOutput` · `claimJudgment` |
| 撤回と新たな根拠 | `impact` · `recheck` · `current_decisions` |

## 結果の読み方

| 記録 | 意味 |
| --- | --- |
| `ready` | 計画は実行可能性の検査に合格しました。実行はまだ始まっていない場合があります。 |
| `partial` | 独立して進められる作業があります。元の問いは未解決です。 |
| `waiting / limit` | 引き継ぎ待ちや未処理の操作がないか、実行予算を使い切っていないかを確認してください。 |
| `completed` | 実行が完了しました。検査結果と受け入れ判定の記録を確認してください。 |
| `accepted: true` | 記録された範囲内で、指定された要件を満たしました。 |
| `accepted: null` | 全体の判定は保留中です。一部の主張にはすでに裏付けがある場合があります。 |

反例によって問いに決着がつく場合があります。ビューアでは答えとその根拠、適用範囲をまとめて示し、矛盾や不足情報を明示するとともに、過去の観測と今回新たに行った作業を区別できるようにします。

## インターフェース仕様

- Codex と同じワークスペースとライブラリを使います。呼び出しのたびに `project_root` に絶対パスを指定します。プロジェクトごとに UUID は異なります。
- 選択した処理記録を固定します。`inspect(receipt=..., view="records")` で `rounds` から実際の `plans` と `executions` をたどります。`coverage` は受け入れ判定とは別に表示します。
- `current=true` を指定し、各実行の `then` と `now` を `recheck` 内で比較します。当初の判定と各資料の完全な IRI は常に表示します。
- 計画の作成、復旧、永続化、根拠の評価はコアに任せます。ビューアは、引き継ぎ事項と未解決の問いをエンジニアに提示します。

[アーキテクチャ](https://github.com/blentry/noema/blob/main/docs/architecture/README.md) · [MCP リファレンス](https://github.com/blentry/noema/blob/main/docs/architecture/local-interfaces.md) · [作成ガイド](https://github.com/blentry/noema/blob/main/docs/architecture/knowledge-and-reuse.md) · [根拠](https://github.com/blentry/noema/blob/main/docs/architecture/evidence-and-assessment.md)
