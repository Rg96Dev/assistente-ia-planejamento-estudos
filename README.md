# Estudo de Caso: Assistente Pessoal de IA e Planner de Estudos para Transição de Carreira

> **Nota de Privacidade e Anonimização:** Em conformidade com as diretrizes do desafio, todos os dados pessoais, institucionais, geográficos, financeiros e familiares deste estudo de caso foram anonimizados ou substituídos por informações genéricas e datas fictícias. Nenhum acesso ao Planner original ou dado sensível é exposto.

## 1. Apresentação

### Finalidade do Assistente

Este projeto documenta a criação e o uso de um **Assistente Pessoal de IA** integrado a um **Planner no Notion**, desenvolvido durante o curso **Santander - Crie seu Assistente de IA (DIO.me)**, com o objetivo de estruturar, executar e acompanhar uma rotina de estudos realista para a conquista da **primeira vaga de estágio em tecnologia**.

### Problema que Resolve

Estudantes em início de graduação que trabalham em jornadas longas e alternadas (como escalas de plantão de 12 horas) costumam enfrentar três barreiras principais ao tentar migrar de área:

1. **Excesso de opções e escopo amplo demais:** tentar estudar linguagens, certificações e ferramentas ao mesmo tempo sem ordem lógica.
2. **Planejamento irreal:** montar cronogramas ideais no papel que ignoram cansaço, energia, compromissos pessoais e descansos obrigatórios, levando à frustração e ao abandono na primeira semana.
3. **Falta de critério de progresso:** listar tarefas vagas (ex.: *"estudar programação"*) sem evidência verificável de conclusão, dependências claras ou plano B para imprevistos.

O assistente foi configurado para atuar como um **parceiro de raciocínio** — separando fatos confirmados, hipóteses e sugestões, fazendo perguntas antes de propor soluções e ajudando a adaptar o plano à rotina real sem tomar decisões no lugar da pessoa usuária.

## 2. Ferramentas e Recursos

Em vez de utilizar o ChatGPT, todo o projeto foi construído e testado utilizando o **ecossistema Google** integrado ao **Notion**, aproveitando também recursos gratuitos de estudo e versionamento:

* **Google Gemini (Assistente Principal):** Utilizado em **todas as etapas do projeto**, desde a exploração inicial do objetivo, quebra em etapas e tarefas verificáveis, análise de rotina, mapeamento de obstáculos e planos B, até a geração de capas personalizadas para o Planner, criação de habilidades (`Skills`) e revisão de textos para publicação na comunidade.
* **Google NotebookLM (Base de Conhecimento / Memória do Projeto):** Utilizado para armazenar fontes, decisões registradas ao longo das conversas, links de referência e o histórico evolutivo do planejamento, permitindo que o Gemini consultasse o contexto exato do projeto em cada interação.
* **Notion (Planner e Central de Acompanhamento):** Estrutura central onde foram organizadas as bases de dados de Objetivos, Etapas e Tarefas, além do uso da IA do Notion para padronização em lote de propriedades.
  * **Referência do Template (página do projeto):** [Acessar referência do Planner no Notion](https://app.notion.com/p/rg-backend/Crie-seu-Assistente-de-IA-438fedb7377980fe94d8f642c052dfe5) *(observação: substituir ou remover o link caso queira manter a página totalmente privada).*
* **GitHub & GitHub Education:** Utilizados como ambiente prático de versionamento (repositório de estudos, *GitHub Flow* com *branch*, *pull request* e *merge*).
* **VSCode:** Ambiente local já configurado para prática de lógica e Orientação a Objetos em Java.

### Links de Referência e Materiais de Estudo Utilizados

* [Playlist – Curso Lógica de Programação e Java](https://youtube.com/playlist?list=PLGxZ4Rq3BOBq0KXHsp5J3PxyFaBIXVs3r&si=zP9FEQV-uS0gdKJg)
* [Microsoft Learn – Trilha GitHub Foundations](https://learn.microsoft.com/en-us/training/paths/github-foundations/)
* [DataCamp – Trilha GitHub Foundations](https://www.datacamp.com/tracks/github-foundations)
* [Guia de Estudos – Certificação GitHub](https://github.com/LadyKerr/github-certification-guide)
* [Agendamento e Detalhes – Exame GitHub Foundations](https://examregistration.github.com/certification/GHF)

## 3. Estrutura do Planner

O Planner foi organizado no Notion para refletir a separação clara entre **visão estratégica** (Objetivos), **estrutura lógica** (5 Etapas padrão) e **execução verificável** (Tarefas com prioridades, datas e planos B).

### Bases de Dados Principais

* **Objetivos:** Registra cada bloco de estudo com objetivo formulado, contexto, ponto de partida, sinais de progresso e dúvidas pendentes.
  * *Objetivo 1:* **Base e Ferramentas** (15 tarefas — foco em *Introdução ao GitHub*, repositório no VSCode, sintaxe básica em Java e início de POO).
  * *Objetivo 2:* **Orientação a Objetos e Dados** (10 tarefas — foco em POO em Java e fundamentos de SQL relacional aplicados a um domínio bancário simples).
* **Tarefas:** Centraliza todas as ações concretas e verificáveis, vinculadas ao respectivo objetivo e classificadas nas **5 etapas padrão**:
  1. `Preparação / Ponto de partida` — validar acessos, materiais, pré-requisitos e ambiente antes de começar.
  2. `Estudo / Base teórica` — consumir o conteúdo principal e registrar anotações curtas.
  3. `Prática guiada` — reproduzir exemplos, exercícios ou fluxos básicos para fixar o conceito.
  4. `Aplicação / Construção` — colocar em prática no próprio projeto, repositório ou entregável.
  5. `Revisão e consolidação` — organizar, documentar o que foi feito e validar o critério de conclusão.

### Propriedades, Relações, Visualizações e Recursos

* **Propriedades da base de Tarefas:** Nome da tarefa, **Objetivos** (Relação), **Etapas** (Seleção com as 5 etapas padrão), **Prioridade** (Alta / Média / Baixa), **Data / Período** (ex.: período fictício de 24/12/2026 a 24/01/2027), **Status** e **Dependências / Plano B**.
* **Visualizações e Templates:**
  * Capa panorâmica personalizada gerada via Gemini para os objetivos.
  * Template de registro de objetivo estruturado em Markdown (*Objetivo formulado, Critério de conclusão, Contexto, Sinais de progresso e Dúvidas pendentes*).
  * Prompt de padronização para a **IA do Notion** atualizar automaticamente a propriedade `Etapas` sem alterar vínculos, datas ou prioridades.

## 4. Skills Criadas e Habilidades Utilizadas

Durante o projeto, foram utilizadas tanto **Habilidades (Skills) instaladas no Google Gemini** quanto **fluxos guiados de engenharia de prompt** adaptados das 5 habilidades fundamentais da trilha.

### Skills Instaladas no Google Gemini

| Nome da Skill | Descrição | Função no Projeto |
| :--- | :--- | :--- |
| **`focus-my-energy`** | *"Ajuste sua carga de trabalho de acordo com a sua energia..."* | Adaptar o plano de estudos à rotina real de plantões e folgas, priorizando tarefas compatíveis com a disposição física e mental e protegendo períodos de descanso. |
| **`match-my-writing-style`** | *"Use when the user asks to draft, revise..."* | Manter a voz autêntica e o tom claro em toda a documentação, registros do Planner no Notion e publicações no fórum da comunidade. |

### Fluxos Adaptados das 5 Habilidades da Trilha

| # | Habilidade da Trilha | Descrição | Função no Projeto |
| :--- | :--- | :--- | :--- |
| 1 | **Esclarecer e registrar um objetivo** | Guia a exploração do objetivo por meio de perguntas estratégicas antes de qualquer plano. | Transformar uma intenção ampla (*"quero um estágio"*) em um objetivo claro, com contexto, critérios e dúvidas pendentes. |
| 2 | **Transformar objetivo em plano de ação** | Quebra o objetivo em etapas lógicas e tarefas concretas com verbo + objeto. | Definir até 3 tarefas por etapa com evidência simples de conclusão, dependências e fatos a verificar. |
| 3 | **Adaptar o plano à rotina** | Analisa a rotina real (escala, sono, energia e compromissos) para separar disponibilidade máxima de capacidade sustentável. | Priorizar até 5 tarefas viáveis por período, preservando descanso e sem sobrecarregar dias cansativos. |
| 4 | **Antecipar obstáculos e definir alternativas** | Mapeia riscos plausíveis para as tarefas agendadas e propõe medidas de prevenção e contingência. | Criar um **Plano B simples** e definir qual ajuste fazer no Planner (reagendar, reduzir escopo, repriorizar ou revisar prazo). |
| 5 | **Revisar o progresso de um objetivo** | Consolida evoluções, valida tarefas concluídas e aponta pendências e próximos passos. | Manter o planejamento vivo, ajustando carga e escopo ao final de cada ciclo. |

## 5. Demonstração Prática

Abaixo está um exemplo real (anonimizado) de execução da **habilidade de Antecipação de Obstáculos e Alternativas**, aplicada às 5 tarefas agendadas do Objetivo 1 (*Base e Ferramentas*) em um período fictício (**24/12/2026 a 24/01/2027**).

### Prompt Enviado ao Gemini

```text
Com base nos prazos teóricos que aprovamos para "Base e Ferramentas", selecione até 5 tarefas com data agendada.
Para cada uma, informe:
- um obstáculo plausível;
- como preveni-lo;
- um Plano B simples se acontecer;
- qual ajuste fazer no Planner (reagendar execução, repriorizar, reduzir escopo ou revisar prazo).
Prefira aproveitar as tarefas já existentes e manter folgas na semana.
```

### Resultado Gerado (Resumo Estruturado)

1. **Acessar e concluir o módulo Introdução ao GitHub**
   * *Execução agendada:* 28/12/2026 (manhã de folga) | *Prazo teórico:* 29/12/2026
   * *Obstáculo plausível:* problema de acesso/login na conta do GitHub Education ou curso anterior ainda em finalização.
   * *Como prevenir:* testar login e abertura do link um dia antes (menos de 5 min).
   * *Plano B simples:* finalizar a pendência primeiro e fazer apenas a leitura/abertura inicial do módulo à noite ou na manhã seguinte.
   * *Ajuste no Planner:* **reagendar execução** para 29/12/2026 ou **reduzir escopo** (concluir metade em cada dia).

2. **Executar o ciclo do GitHub Flow (branch, alteração, pull request e merge)**
   * *Execução agendada:* 29/12/2026 (manhã de folga) | *Prazo teórico:* 30/12/2026
   * *Obstáculo plausível:* dúvida técnica no fluxo fazendo a tarefa passar do tempo estimado e invadir o descanso.
   * *Como prevenir:* seguir apenas o passo a passo guiado do módulo, sem configurações extras.
   * *Plano B simples:* anotar onde travou, encerrar no horário previsto e resolver só o ponto travado em 20–30 min na janela noturna seguinte.
   * *Ajuste no Planner:* **reagendar execução** do trecho restante ou **reduzir escopo** (parar em *branch + commit* se necessário).

3. **Registrar um resumo dos conceitos do GitHub Flow**
   * *Execução agendada:* 30/12/2026 (noite, 20h00–21h00) | *Prazo teórico:* 05/01/2027
   * *Obstáculo plausível:* cansaço acumulado pós-plantão de 12h + preparativos de fim de ano.
   * *Como prevenir:* definir antes o local da anotação e limitar o texto a tópicos curtos dos 5 conceitos (*repositório, branch, commit, pull request e merge*).
   * *Plano B simples:* gravar um áudio de 2 minutos ou escrever 1 frase simples por conceito.
   * *Ajuste no Planner:* **reduzir escopo** (tópicos curtos) ou **reagendar execução** para 05/01/2027.

4. **Criar o repositório de estudos no GitHub com um README.md inicial**
   * *Execução agendada:* 05/01/2027 (noite, 20h00–21h00) | *Prazo teórico:* 06/01/2027
   * *Obstáculo plausível:* cansaço no retorno de viagem previsto somado ao primeiro plantão após o descanso.
   * *Como prevenir:* definir previamente apenas o nome do repositório e 2 linhas de descrição.
   * *Plano B simples:* criar o repositório com o `README.md` automático do próprio GitHub (menos de 5 min) e editar depois.
   * *Ajuste no Planner:* **reduzir escopo** (README mínimo) ou **reagendar execução** para 06/01/2027.

5. **Organizar a estrutura de pastas local no VSCode**
   * *Execução agendada:* 07/01/2027 (noite, 20h00–21h00) | *Prazo teórico:* 08/01/2027
   * *Obstáculo plausível:* imprevisto doméstico à noite ou perda de foco tentando definir a "melhor" organização.
   * *Como prevenir:* adotar uma estrutura mínima já definida (`/sintaxe-basica` e `/poo`).
   * *Plano B simples:* criar apenas a pasta raiz e as duas subpastas vazias pelo explorador de arquivos (menos de 5 min).
   * *Ajuste no Planner:* **reduzir escopo** (estrutura mínima) ou **reagendar execução** para 08/01/2027.

## 6. Aprendizados e Próximos Passos

* **Principal aprendizado:** Dar contexto real e impor regras claras à IA (separar fatos, hipóteses e sugestões; exigir evidências verificáveis; preservar descanso) transforma o assistente em um parceiro estratégico que evita planos irreais e *burnout*.
* **Próximos passos:**
  1. Executar o plano de estudos do Objetivo 1 (*Base e Ferramentas*) a partir da conclusão do curso atual.
  2. Revisar o progresso e a disponibilidade semanal ao final do primeiro ciclo (início de 2027).
  3. Avançar para o Objetivo 2 (*Orientação a Objetos e Dados*) e atualizar o repositório público no GitHub como portfólio prático.
