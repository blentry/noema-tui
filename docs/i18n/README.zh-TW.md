<p align="center"><img src="../../docs/assets/noema.svg" width="76" height="76" alt=""></p>

<h1 align="center">Noema TUI</h1>

<p align="center"><strong>NOEMA</strong> &nbsp;·&nbsp; Nested, Ontology-guided Engineering Methods Architecture</p>
<p align="center"><samp>設計階段</samp></p>
<p align="center"><a href="https://github.com/blentry/noema/blob/main/docs/i18n/README.zh-TW.md">核心</a> &nbsp; / &nbsp; <a href="https://github.com/blentry/noema-components/blob/main/docs/i18n/README.zh-TW.md">元件庫</a> &nbsp; / &nbsp; <strong>終端機檢視器</strong></p>

<p align="center">
  <a href="../../README.md">English</a> · <a href="../../docs/i18n/README.zh-CN.md">简体中文</a> · <strong>繁體中文</strong> · <a href="../../docs/i18n/README.ja.md">日本語</a> · <a href="../../docs/i18n/README.ko.md">한국어</a><br>
  <a href="../../docs/i18n/README.es.md">Español</a> · <a href="../../docs/i18n/README.fr.md">Français</a> · <a href="../../docs/i18n/README.de.md">Deutsch</a> · <a href="../../docs/i18n/README.pt-BR.md">Português</a> · <a href="../../docs/i18n/README.ru.md">Русский</a>
</p>

---

**在終端機追溯工程問題的求解過程。**

依照設計，檢視器會從最初的目標開始，追蹤同一個問題歷經的變更、執行過程與各項檢查。工程師在 Codex 中做決定，檢視器則讀取同一份專案紀錄。

> [!NOTE]
> 這個儲存庫說明檢視器的設計與介面。目前尚無可安裝的終端機應用程式。若想立即使用 Noema，請先從核心開始。 [快速入門](https://github.com/blentry/noema/blob/main/docs/i18n/README.zh-TW.md)

## 在終端機檢視回執

這張畫面草圖呈現更正電價後的結果。兩組功率時間序列都來自先前的模擬，這次只重新計算電費。 [儲能效益比較](https://github.com/blentry/noema-components/tree/main/authoring/earth/storage-economic-comparison/)

```text
noema  /  更正後的電價

  電能費淨額
    啟用儲能    51.25
    停用儲能    51.00
    節省金額    −0.25

  completed    accepted = true
  reused = 2   work = 1
```

計算結果已通過檢核。按更正後的電價計費，啟用儲能仍多花約 0.25。這項結論僅適用於本次提供的功率時間序列與電價。

## 檢視畫面與資料來源

| 檢視畫面 | 資料來源 |
| --- | --- |
| 專案與待解問題 | `open-project` · `inspect(task=...)` |
| 變更與成果沿用 | `base` · `changes` · `work` · `reused` |
| 方法與既有成果 | `discover` · `history` · `explore` |
| 固定方案與可調整方案 | `study.rows` · `shared` · `per_scenario` · `adjustable` |
| 計畫與輸入綁定 | `positionRecord` · `stageInput` · `inputValues` |
| 活動與主張的佐證 | `decisionRecord` · `returnedOutput` · `claimJudgment` |
| 撤回紀錄與新證據 | `impact` · `recheck` · `current_decisions` |

## 解讀結果

| 紀錄 | 意義 |
| --- | --- |
| `ready` | 計畫已通過可行性檢查，可能尚未執行。 |
| `partial` | 已有可獨立使用的成果，原問題仍待解決。 |
| `waiting / limit` | 請查看是否有交接事項或待處理的動作，並確認執行額度是否已用盡。 |
| `completed` | 執行完畢。請查看檢查結果與驗收紀錄。 |
| `accepted: true` | 在紀錄所載的範圍內，已符合所列要求。 |
| `accepted: null` | 整體結果尚待判定，部分主張可能已有證據支持。 |

一個反例就可能讓問題有定論。檢視器應一併呈現答案、證據及其適用範圍，標示證據衝突與資料缺口，並區分先前的觀測與本次新執行的活動。

## 介面契約

- 使用與 Codex 相同的工作區及元件庫。每次呼叫都要以絕對路徑指定 `project_root`。每個專案都有各自的 UUID。
- 固定要檢視的回執。使用 `inspect(receipt=..., view="records")`，從 `rounds` 逐輪追溯實際採用的計畫 `plans` 與執行紀錄 `executions`。將搜尋涵蓋範圍 `coverage` 與驗收結果分開顯示。
- 設定 `current=true` 後，請逐一比對每次執行當時的紀錄 `then` 與目前的查核結果 `now`。兩者都列在 `recheck` 中。畫面上應保留原始判定與完整的材料 IRI。
- 規劃、執行復原、資料保存與證據評估都由核心負責。工程師可透過檢視器查看交接事項與待解問題。

[系統架構](https://github.com/blentry/noema/blob/main/docs/architecture/README.md) · [MCP 參考手冊](https://github.com/blentry/noema/blob/main/docs/architecture/local-interfaces.md) · [元件撰寫指南](https://github.com/blentry/noema/blob/main/docs/architecture/knowledge-and-reuse.md) · [證據](https://github.com/blentry/noema/blob/main/docs/architecture/evidence-and-assessment.md)
