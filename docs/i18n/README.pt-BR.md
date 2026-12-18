<p align="center"><img src="../assets/noema.svg" width="76" height="76" alt="Noema logo"></p>

<h1 align="center">Noema TUI</h1>

<p align="center"><strong>NOEMA</strong> &nbsp;·&nbsp; Nested, Ontology-guided Engineering Methods Architecture</p>
<p align="center"><samp>Processos explícitos de engenharia</samp></p>
<p align="center"><a href="https://github.com/blentry/noema/blob/main/docs/i18n/README.pt-BR.md">Núcleo</a> &nbsp; / &nbsp; <a href="https://github.com/blentry/noema-components/blob/main/docs/i18n/README.pt-BR.md">Componentes</a> &nbsp; / &nbsp; <strong>Visualizador para o terminal</strong></p>

<p align="center">
  <a href="../../README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a><br>
  <a href="README.es.md">Español</a> · <a href="README.fr.md">Français</a> · <a href="README.de.md">Deutsch</a> · <strong>Português</strong> · <a href="README.ru.md">Русский</a>
</p>

---

**Uma visão no terminal do trabalho explícito de engenharia e de suas evidências.**

Este repositório define o contrato de design do visualizador. Não há aplicativo instalável. Use o núcleo Noema para executar processos e consultar registros.

O visualizador apresenta raiz escolhida, revisões, tipos e vínculos, chamadas reais, perguntas, artefatos, verificações e fontes reutilizadas. O núcleo cuida da execução, persistência, recuperação e avaliação das evidências.

As perguntas distinguem `choice`, `fact`, `assumption` e `evidence`. Estado do processo, veredicto e aceitação são exibidos separadamente, preservando eventos originais, condições, conflitos e referências SHA-256 completas.

As cinco entradas são `open_project`, `discover`, `advance`, `inspect` e `operate`. Em `advance`, `action` é `start`, `resume` ou `revise`, e `mode` é `preview` ou `run`.

`discover` usa `offset` e `limit` para retornar listas compactas `components` e `leads` em ordem determinística, com paginação em `pages`. O campo opcional `metadata.aliases` admite termos de busca multilíngues. Após a escolha explícita, `inspect(component=ref, libraries=[...])` retorna a definição completa, o IR tipado e os materiais. Inspeções de componente, execução e operação são mutuamente exclusivas. Cada página admite até 100 itens. `match` explica a consulta normalizada, os descritores que contribuem, a classificação e os filtros exatos de conceito ou relação.

`advance` retorna por padrão uma visão compacta com ponteiros para o registro completo. Escalares pequenos podem incluir seu valor exato, sem truncamento silencioso. `detail=true` retorna o resultado canônico completo sem alterar o resumo de idempotência. A prévia compartilha a semântica de vínculos e controle da execução, sem cálculo científico nem mudanças em respostas, caches ou estados de materiais. Separa entradas ou escolhas ausentes, resultados de cálculo adiados e erros. Apenas o ramo escolhido consome as entradas necessárias. Valores explícitos inválidos são erros, e `None` é um valor fornecido sujeito ao esquema.

Métodos tipados usam `{"inputs":{slot:offered},"outputs":{slot:offered}}`. Após completar nomes idênticos, os dois mapeamentos devem ser bijeções totais. Não se inferem conversões de unidades ou protocolos. `extract` escolhe um quadro realmente concluído com `invocation="root"` por padrão ou um caminho aninhado registrado, fixando recursivamente escolhas dinâmicas e fontes. Abrir uma entrada remove juntos seu valor padrão e sua fonte. `open_methods` usa caminhos locais exatos, incluindo chamadas aninhadas, e rejeita posições numéricas.

A avaliação cobre o ciclo de vida e uma auditoria de custos frente a código comum com as mesmas fontes. Não inclui estudo de modelos pagos nem demonstra ganhos de eficiência humana ou de IA.

`operate` oferece `inspect_lead` para ler uma fonte escolhida, `select_lead` para selecioná-la explicitamente como `reference`, `method` ou `evidence`, e `recheck` para reavaliar evidências registradas sem execução científica. Fontes e condições são preservadas. As afirmações do projeto receptor precisam de sua própria avaliação aplicável.

Um registro SQLite local guarda execuções, eventos, perguntas e julgamentos. SHA-256 identifica os bytes. Cálculos puros são reutilizáveis com contratos, entradas, código e ambiente idênticos. Leituras e ações externas são executadas novamente. Estado físico e origem simulada ficam separados.

## Documentação

[English](../../README.md) · [Design](../design.md) · [Core interfaces](https://github.com/blentry/noema/blob/main/docs/architecture/local-interfaces.md) · [Evidence](https://github.com/blentry/noema/blob/main/docs/architecture/evidence-and-assessment.md)
