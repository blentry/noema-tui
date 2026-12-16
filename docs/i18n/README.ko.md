<p align="center"><img src="../assets/noema.svg" width="76" height="76" alt="Noema logo"></p>

<h1 align="center">Noema TUI</h1>

<p align="center"><strong>NOEMA</strong> &nbsp;·&nbsp; Nested, Ontology-guided Engineering Methods Architecture</p>
<p align="center"><samp>명시적 엔지니어링 프로세스</samp></p>
<p align="center"><a href="https://github.com/blentry/noema/blob/main/docs/i18n/README.ko.md">코어</a> &nbsp; / &nbsp; <a href="https://github.com/blentry/noema-components/blob/main/docs/i18n/README.ko.md">컴포넌트</a> &nbsp; / &nbsp; <strong>터미널 뷰어</strong></p>

<p align="center">
  <a href="../../README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <strong>한국어</strong><br>
  <a href="README.es.md">Español</a> · <a href="README.fr.md">Français</a> · <a href="README.de.md">Deutsch</a> · <a href="README.pt-BR.md">Português</a> · <a href="README.ru.md">Русский</a>
</p>

---

**명시적인 엔지니어링 작업과 증거를 터미널에서 살펴봅니다.**

이 저장소는 터미널 뷰어의 설계 계약을 정의합니다. 설치 가능한 애플리케이션은 없습니다. 프로세스 실행과 기록 확인에는 Noema 코어를 사용하세요.

선택한 루트, 리비전, 형식과 연결, 실제 호출, 질문, 산출물, 검사, 재사용 출처를 표시합니다. 실행, 저장, 복구, 증거 평가는 코어가 담당합니다.

질문 목적은 `choice`, `fact`, `assumption`, `evidence`로 구분합니다. 프로세스 상태, 주장 판정, 수락을 각각 표시하고 원본 이벤트, 조건, 충돌, 전체 SHA-256 참조를 보존합니다.

다섯 진입점은 `open_project`, `discover`, `advance`, `inspect`, `operate`입니다. `advance`의 `action`은 `start`, `resume`, `revise`이며 `mode`는 `preview` 또는 `run`입니다. 미리보기에서는 과학 계산을 실행하지 않습니다.

`operate`의 `inspect_lead`는 선택한 출처를 읽고, `select_lead`는 `reference`, `method`, `evidence` 중 용도를 명시해 가져옵니다. `recheck`는 과학 계산을 실행하지 않고 기록된 증거를 재평가합니다. 출처와 조건은 유지됩니다. 수신 프로젝트의 주장에는 해당 주장에 적용할 수 있는 별도 평가가 필요합니다.

로컬 SQLite 원장이 실행, 이벤트, 질문, 판정을 저장하며 SHA-256이 고정 바이트를 식별합니다. 순수 계산은 계약·입력·코드·환경이 정확히 일치할 때 재사용할 수 있습니다. 읽기와 외부 동작은 새로 실행합니다. 물리적 재료 상태와 시뮬레이션 출처는 따로 기록합니다.

## 관련 문서

[English](../../README.md) · [Design](../design.md) · [Core interfaces](https://github.com/blentry/noema/blob/main/docs/architecture/local-interfaces.md) · [Evidence](https://github.com/blentry/noema/blob/main/docs/architecture/evidence-and-assessment.md)
