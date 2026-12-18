<p align="center"><img src="../assets/noema.svg" width="76" height="76" alt="Noema logo"></p>

<h1 align="center">Noema TUI</h1>

<p align="center"><strong>NOEMA</strong> &nbsp;·&nbsp; Nested, Ontology-guided Engineering Methods Architecture</p>
<p align="center"><samp>顯式工程程序</samp></p>
<p align="center"><a href="https://github.com/blentry/noema/blob/main/docs/i18n/README.zh-TW.md">核心</a> &nbsp; / &nbsp; <a href="https://github.com/blentry/noema-components/blob/main/docs/i18n/README.zh-TW.md">元件庫</a> &nbsp; / &nbsp; <strong>終端機檢視器</strong></p>

<p align="center">
  <a href="../../README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <strong>繁體中文</strong> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a><br>
  <a href="README.es.md">Español</a> · <a href="README.fr.md">Français</a> · <a href="README.de.md">Deutsch</a> · <a href="README.pt-BR.md">Português</a> · <a href="README.ru.md">Русский</a>
</p>

---

**在終端機查看顯式工程程序與證據。**

本倉描述終端檢視器的設計契約，目前沒有可安裝應用程式。可使用 Noema 核心執行程序與查看記錄。

檢視器應呈現已選根元件、修訂、型別與繫結、實際呼叫、問題、成品、檢查及重用來源。執行、儲存、恢復與證據判斷由核心負責。

問題依 `choice`、`fact`、`assumption`、`evidence` 區分。介面應將程序狀態、主張結論與驗收分開顯示，並保留原始事件、條件、衝突與完整 SHA-256 參照。

五個入口為 `open_project`、`discover`、`advance`、`inspect`、`operate`。`advance` 的 `action` 為 `start`、`resume` 或 `revise`，`mode` 為 `preview` 或 `run`。

`discover` 使用 `offset` 與 `limit` 傳回確定性排序的精簡 `components`、`leads` 陣列，分頁資訊位於 `pages`。可選的 `metadata.aliases` 提供多語言搜尋詞。明確選擇後，以 `inspect(component=ref, libraries=[...])` 讀取完整定義、具型別的 IR 與素材；元件、執行、操作三種檢視互斥。 每頁最多 100 項。`match` 說明正規化查詢、參與比對的描述欄位、排序等級及精確概念或關係篩選。

`advance` 預設傳回精簡顯示與完整紀錄的指標，小型純量可附原值，不會靜默截斷值。`detail=true` 傳回完整規範結果，顯示選項不計入冪等摘要。預覽採用執行時的繫結與控制語意，不執行科學計算，也不更改答案、快取或材料狀態；缺少的輸入與選擇、延後計算結果、錯誤分別呈現。僅所選分支按需使用輸入，明確無效的值會報錯，`None` 是須通過結構描述驗證的已提供值。

具型別的方法對應採用 `{"inputs":{slot:offered},"outputs":{slot:offered}}`，同名補全後必須為完整雙射，不推斷單位或協定轉換。`extract` 預設以 `invocation="root"` 選取實際完成的框架，也可選擇已記錄的巢狀呼叫，遞迴固定動態選擇與來源。開放輸入會同時移除預設值及其來源。 `open_methods` 使用精確區域路徑，可含巢狀呼叫路徑，不接受數字序號。

評估範圍為生命週期核驗與同源一般程式碼成本稽核，不包含付費模型研究，也不據此宣稱人或 AI 的效率提升。

`operate` 的 `inspect_lead` 讀取已選來源，`select_lead` 按 `reference`、`method` 或 `evidence` 用途明確取用，`recheck` 不執行科學程式而複核已記錄證據。來源與條件保持不變，接收工程的主張仍需自身適用性評估。

本機 SQLite 帳本保存執行、事件、問題與檢查結果，SHA-256 識別固定內容。純計算僅於契約、輸入、程式碼與環境完全符合時重用；讀取和外部動作重新執行。材料狀態與模擬來源分別記錄。

## 延伸閱讀

[English](../../README.md) · [Design](../design.md) · [Core interfaces](https://github.com/blentry/noema/blob/main/docs/architecture/local-interfaces.md) · [Evidence](https://github.com/blentry/noema/blob/main/docs/architecture/evidence-and-assessment.md)
