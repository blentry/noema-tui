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

五個入口為 `open_project`、`discover`、`advance`、`inspect`、`operate`。`advance` 的 `action` 為 `start`、`resume` 或 `revise`，`mode` 為 `preview` 或 `run`。預覽不執行科學計算。

`operate` 的 `inspect_lead` 讀取已選來源，`select_lead` 按 `reference`、`method` 或 `evidence` 用途明確取用，`recheck` 不執行科學程式而複核已記錄證據。來源與條件保持不變，接收工程的主張仍需自身適用性評估。

本機 SQLite 帳本保存執行、事件、問題與檢查結果，SHA-256 識別固定內容。純計算僅於契約、輸入、程式碼與環境完全符合時重用；讀取和外部動作重新執行。材料狀態與模擬來源分別記錄。

## 延伸閱讀

[English](../../README.md) · [Design](../design.md) · [Core interfaces](https://github.com/blentry/noema/blob/main/docs/architecture/local-interfaces.md) · [Evidence](https://github.com/blentry/noema/blob/main/docs/architecture/evidence-and-assessment.md)
