<p align="center"><img src="../../docs/assets/noema.svg" width="76" height="76" alt=""></p>

<h1 align="center">Noema TUI</h1>

<p align="center"><strong>NOEMA</strong> &nbsp;·&nbsp; Nested, Ontology-guided Engineering Methods Architecture</p>
<p align="center"><samp>Em fase de projeto</samp></p>
<p align="center"><a href="https://github.com/blentry/noema/blob/main/docs/i18n/README.pt-BR.md">Núcleo</a> &nbsp; / &nbsp; <a href="https://github.com/blentry/noema-components/blob/main/docs/i18n/README.pt-BR.md">Componentes</a> &nbsp; / &nbsp; <strong>Visualizador para o terminal</strong></p>

<p align="center">
  <a href="../../README.md">English</a> · <a href="../../docs/i18n/README.zh-CN.md">简体中文</a> · <a href="../../docs/i18n/README.zh-TW.md">繁體中文</a> · <a href="../../docs/i18n/README.ja.md">日本語</a> · <a href="../../docs/i18n/README.ko.md">한국어</a><br>
  <a href="../../docs/i18n/README.es.md">Español</a> · <a href="../../docs/i18n/README.fr.md">Français</a> · <a href="../../docs/i18n/README.de.md">Deutsch</a> · <strong>Português</strong> · <a href="../../docs/i18n/README.ru.md">Русский</a>
</p>

---

**Uma visão, no terminal, do trabalho que fundamenta uma resposta de engenharia.**

O visualizador proposto acompanha uma pergunta desde o objetivo original, passando pelas alterações, pelas execuções e por cada verificação. O engenheiro toma as decisões no Codex. O visualizador lê os mesmos registros do projeto.

> [!NOTE]
> Este repositório descreve o projeto e a interface. Ainda não há um aplicativo de terminal disponível para instalação. Para usar o Noema hoje, comece pelo núcleo. [Início rápido](https://github.com/blentry/noema/blob/main/docs/i18n/README.pt-BR.md)

## Um recibo no terminal

Este esboço da interface mostra uma correção de preço. As duas séries de potência vêm de simulações anteriores. Apenas a conta foi recalculada. [Comparação com e sem armazenamento](https://github.com/blentry/noema-components/tree/main/authoring/earth/storage-economic-comparison/)

```text
noema  /  Tarifa revisada

  Cobrança líquida pelo consumo de energia
    Com armazenamento    51.25
    Sem armazenamento    51.00
    Economia             −0.25

  completed    accepted = true
  reused = 2   work = 1
```

O cálculo passou nas verificações. Com a tarifa revisada, a conta com armazenamento ainda supera a conta sem armazenamento em cerca de 0.25. Essa conclusão vale somente para as séries de potência e os preços fornecidos.

## Visualizações e fontes

| Visualização | Fonte |
| --- | --- |
| Projeto e questões em aberto | `open-project` · `inspect(task=...)` |
| Alterações e reutilização | `base` · `changes` · `work` · `reused` |
| Métodos e resultados anteriores | `discover` · `history` · `explore` |
| Opções fixas e ajustáveis | `study.rows` · `shared` · `per_scenario` · `adjustable` |
| Plano e vínculos das entradas | `positionRecord` · `stageInput` · `inputValues` |
| Evidências das atividades e das afirmações | `decisionRecord` · `returnedOutput` · `claimJudgment` |
| Retirada de revisões e novas evidências | `impact` · `recheck` · `current_decisions` |

## Como interpretar um resultado

| Registro | Significado |
| --- | --- |
| `ready` | O plano passou nas verificações de viabilidade. A execução ainda pode estar pendente. |
| `partial` | Já há resultados de tarefas independentes. A questão original continua em aberto. |
| `waiting / limit` | Verifique se há uma solicitação de intervenção, uma ação pendente ou um orçamento esgotado. |
| `completed` | A execução terminou. Consulte as verificações e o registro de aceitação. |
| `accepted: true` | Os requisitos declarados foram atendidos dentro do escopo registrado. |
| `accepted: null` | O parecer geral continua em aberto. Algumas afirmações já podem ter respaldo nas evidências. |

Um contraexemplo pode resolver uma questão. O visualizador deve apresentar a resposta, as evidências e o escopo delas em conjunto. Também deve indicar conflitos e informações ausentes e distinguir observações anteriores de atividades realizadas na execução atual.

## Contrato da interface

- Use o mesmo espaço de trabalho e a mesma biblioteca que o Codex. Informe o caminho absoluto do projeto em `project_root` a cada chamada. Os projetos têm UUIDs distintos.
- Fixe o recibo selecionado. Use `inspect(receipt=..., view="records")` para percorrer `rounds` e identificar em `plans` e `executions` os planos e as execuções reais de cada rodada. Exiba `coverage` separadamente do resultado da aceitação.
- Com `current=true`, compare `then` e `now` em cada execução de `recheck`. Mantenha visíveis os pareceres originais e os IRIs completos dos materiais.
- Deixe o planejamento, a recuperação, a persistência e a avaliação das evidências a cargo do núcleo. O visualizador mostra ao engenheiro as solicitações de intervenção e as questões em aberto.

[Arquitetura](https://github.com/blentry/noema/blob/main/docs/architecture/README.md) · [Referência do MCP](https://github.com/blentry/noema/blob/main/docs/architecture/local-interfaces.md) · [Guia de autoria](https://github.com/blentry/noema/blob/main/docs/architecture/knowledge-and-reuse.md) · [Evidências](https://github.com/blentry/noema/blob/main/docs/architecture/evidence-and-assessment.md)
