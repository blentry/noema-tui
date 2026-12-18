<p align="center"><img src="../assets/noema.svg" width="76" height="76" alt="Noema logo"></p>

<h1 align="center">Noema TUI</h1>

<p align="center"><strong>NOEMA</strong> &nbsp;·&nbsp; Nested, Ontology-guided Engineering Methods Architecture</p>
<p align="center"><samp>显式工程过程</samp></p>
<p align="center"><a href="https://github.com/blentry/noema/blob/main/docs/i18n/README.zh-CN.md">核心</a> &nbsp; / &nbsp; <a href="https://github.com/blentry/noema-components/blob/main/docs/i18n/README.zh-CN.md">组件库</a> &nbsp; / &nbsp; <strong>终端查看器</strong></p>

<p align="center">
  <a href="../../README.md">English</a> · <strong>简体中文</strong> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a><br>
  <a href="README.es.md">Español</a> · <a href="README.fr.md">Français</a> · <a href="README.de.md">Deutsch</a> · <a href="README.pt-BR.md">Português</a> · <a href="README.ru.md">Русский</a>
</p>

---

**在终端中查看显式工程过程与证据。**

本仓描述终端查看器的设计契约，目前没有可安装应用。可使用 Noema 核心执行过程和查看记录。

查看器应展示已选根组件、修订、类型与连接、实际调用、问题、制品、检查和复用来源。执行、存储、恢复和证据判断由核心负责。

问题按 `choice`、`fact`、`assumption`、`evidence` 区分。界面应将过程状态、主张结论与验收分别展示，并保留原始事件、条件、冲突及完整 SHA-256 引用。

五个入口为 `open_project`、`discover`、`advance`、`inspect`、`operate`。`advance` 的 `action` 是 `start`、`resume` 或 `revise`，`mode` 是 `preview` 或 `run`。

`discover` 用 `offset` 和 `limit` 返回确定性排序的精简 `components`、`leads` 数组，分页信息位于 `pages`。可选 `metadata.aliases` 提供多语言检索词。明确选择后，用 `inspect(component=ref, libraries=[...])` 读取完整定义、有类型的 IR 和素材；组件、运行、操作三种检查互斥。 每页最多 100 项。`match` 解释规范化查询、参与匹配的描述字段、排序等级及精确概念或关系过滤。

`advance` 默认返回精简展示与完整记录的指针，小型标量可附原值，不静默截断值。`detail=true` 返回完整规范结果，展示选项不计入幂等摘要。预览采用运行时的绑定和控制语义，不执行科学计算，也不更改答案、缓存或材料状态；缺失输入与选择、延后计算结果、错误分别呈现。仅所选分支按需消费输入，显式无效值报错，`None` 是须通过模式校验的已提供值。

类型化方法映射采用 `{"inputs":{slot:offered},"outputs":{slot:offered}}`，同名补全后必须为完整双射，不推断单位或协议转换。`extract` 默认以 `invocation="root"` 选择实际完成的帧，也可选择已记录的嵌套调用，递归固定动态选择与来源。开放输入同时移除默认值及其来源。 `open_methods` 使用精确局部路径，可含嵌套调用路径，不接受数字序号。

评估范围为生命周期核验与同源普通代码成本审计，不包含付费模型研究，也不据此宣称人或 AI 的效率提升。

`operate` 的 `inspect_lead` 读取已选来源，`select_lead` 按 `reference`、`method` 或 `evidence` 用途明确取用，`recheck` 不执行科学代码而复核已记录证据。来源与条件保持不变，接收工程的主张仍需自身适用性评估。

本地 SQLite 账本保存运行、事件、问题和检查结果，SHA-256 标识固定字节。纯计算仅在契约、输入、代码和环境完全匹配时复用；读取和外部动作重新执行。材料状态与模拟来源分别记录。

## 继续阅读

[English](../../README.md) · [Design](../design.md) · [Core interfaces](https://github.com/blentry/noema/blob/main/docs/architecture/local-interfaces.md) · [Evidence](https://github.com/blentry/noema/blob/main/docs/architecture/evidence-and-assessment.md)
