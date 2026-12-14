<p align="center"><img src="../../docs/assets/noema.svg" width="76" height="76" alt=""></p>

<h1 align="center">Noema TUI</h1>

<p align="center"><strong>NOEMA</strong> &nbsp;·&nbsp; Nested, Ontology-guided Engineering Methods Architecture</p>
<p align="center"><samp>설계 단계</samp></p>
<p align="center"><a href="https://github.com/blentry/noema/blob/main/docs/i18n/README.ko.md">코어</a> &nbsp; / &nbsp; <a href="https://github.com/blentry/noema-components/blob/main/docs/i18n/README.ko.md">컴포넌트</a> &nbsp; / &nbsp; <strong>터미널 뷰어</strong></p>

<p align="center">
  <a href="../../README.md">English</a> · <a href="../../docs/i18n/README.zh-CN.md">简体中文</a> · <a href="../../docs/i18n/README.zh-TW.md">繁體中文</a> · <a href="../../docs/i18n/README.ja.md">日本語</a> · <strong>한국어</strong><br>
  <a href="../../docs/i18n/README.es.md">Español</a> · <a href="../../docs/i18n/README.fr.md">Français</a> · <a href="../../docs/i18n/README.de.md">Deutsch</a> · <a href="../../docs/i18n/README.pt-BR.md">Português</a> · <a href="../../docs/i18n/README.ru.md">Русский</a>
</p>

---

**공학적 질문의 답을 도출한 과정을 터미널에서 살펴봅니다.**

설계 중인 뷰어는 하나의 질문에 대해 최초 목표부터 변경 사항, 실행 내역, 개별 검사까지 추적합니다. 엔지니어는 Codex에서 결정을 내리고 뷰어는 같은 프로젝트 기록을 읽습니다.

> [!NOTE]
> 이 저장소는 설계와 인터페이스를 설명합니다. 아직 설치할 수 있는 터미널 애플리케이션은 없습니다. 지금 Noema를 사용하려면 코어부터 시작하세요. [빠른 시작](https://github.com/blentry/noema/blob/main/docs/i18n/README.ko.md)

## 터미널에서 보는 처리 기록

이 화면 예시는 단가를 정정한 경우를 보여 줍니다. 두 전력 시계열은 이전 시뮬레이션에서 가져왔고, 이번에 새로 계산한 항목은 요금뿐입니다. [전력 저장 여부에 따른 요금 비교](https://github.com/blentry/noema-components/tree/main/authoring/earth/storage-economic-comparison/)

```text
noema  /  정정된 요금 단가

  순 전력량 요금
    저장 장치 사용      51.25
    저장 장치 미사용    51.00
    절감액              −0.25

  completed    accepted = true
  reused = 2   work = 1
```

계산 결과가 검사를 통과했습니다. 정정된 단가를 적용해도 저장 장치를 사용할 때 요금이 약 0.25 더 높습니다. 이 결론은 제공된 전력 시계열과 단가에만 적용됩니다.

## 화면과 데이터 출처

| 화면 | 출처 |
| --- | --- |
| 프로젝트와 미해결 질문 | `open-project` · `inspect(task=...)` |
| 변경 및 재사용 | `base` · `changes` · `work` · `reused` |
| 방법과 이전 결과 | `discover` · `history` · `explore` |
| 고정 선택지와 조정 가능한 선택지 | `study.rows` · `shared` · `per_scenario` · `adjustable` |
| 계획과 입력값 연결 | `positionRecord` · `stageInput` · `inputValues` |
| 활동과 주장을 뒷받침하는 근거 | `decisionRecord` · `returnedOutput` · `claimJudgment` |
| 철회와 새로운 근거 | `impact` · `recheck` · `current_decisions` |

## 결과 해석

| 기록 | 의미 |
| --- | --- |
| `ready` | 계획이 실행 가능성 검사를 통과했습니다. 아직 실행을 시작하지 않았을 수 있습니다. |
| `partial` | 독립적으로 진행할 수 있는 작업이 있습니다. 원래 질문은 아직 해결되지 않았습니다. |
| `waiting / limit` | 인계할 사항이나 대기 중인 작업이 있는지, 실행 예산을 모두 소진했는지 확인하세요. |
| `completed` | 실행이 끝났습니다. 검사 결과와 수용 여부에 대한 판정 기록을 확인하세요. |
| `accepted: true` | 기록된 범위에서 명시된 요구 사항을 충족했습니다. |
| `accepted: null` | 종합 판정은 아직 내려지지 않았습니다. 일부 주장은 이미 근거가 확보되었을 수 있습니다. |

반례 하나로 질문에 답할 수 있습니다. 뷰어는 답과 그 근거, 적용 범위를 함께 보여 주어야 합니다. 서로 상충하는 내용과 누락된 정보를 표시하고 이전 관측과 새로 수행한 활동을 구분해야 합니다.

## 인터페이스 명세

- Codex와 같은 작업 공간과 라이브러리를 사용하세요. 호출할 때마다 `project_root`에 절대 경로를 지정하세요. 프로젝트마다 UUID가 다릅니다.
- 선택한 처리 기록을 고정하세요. `inspect(receipt=..., view="records")`로 `rounds`에서 실제 `plans`와 `executions`를 추적하세요. `coverage`는 수용 여부와 구분해 표시하세요.
- `current=true`를 지정하고 각 실행의 `then`과 `now`를 `recheck`에서 비교하세요. 최초 판정과 각 자료의 전체 IRI는 항상 볼 수 있게 하세요.
- 계획 수립, 복구, 영구 저장, 근거 평가는 코어에 맡깁니다. 뷰어는 엔지니어에게 인계 사항과 아직 답을 얻지 못한 질문을 보여 줍니다.

[아키텍처](https://github.com/blentry/noema/blob/main/docs/architecture/README.md) · [MCP 참조 문서](https://github.com/blentry/noema/blob/main/docs/architecture/local-interfaces.md) · [작성 가이드](https://github.com/blentry/noema/blob/main/docs/architecture/knowledge-and-reuse.md) · [근거](https://github.com/blentry/noema/blob/main/docs/architecture/evidence-and-assessment.md)
