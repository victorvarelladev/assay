# Assay: arquitetura

> **Nome provisório.** "Assay" é o nome de um ensaio de laboratório que mede a qualidade de um material.
> Vamos trocar depois.
> Status: desenho aprovado em conversa, nada construído ainda. As fases estão no [ROADMAP.md](ROADMAP.md).
> Idioma: português agora. Depois espanhol (idioma nativo do portfólio, por ser na Espanha) e inglês.

## 1. O problema

As empresas hoje deixam a IA mexer no código delas: Copilot, Cursor, Claude Code, agentes internos.
Nenhuma consegue responder com dados a três perguntas:

1. **Essa IA funciona bem no *nosso* código?** Benchmarks públicos não usam o seu código.
2. **A versão nova é melhor que a anterior?** Um prompt, modelo ou etapa de busca novos podem piorar
   tudo sem ninguém perceber.
3. **Dá para confiar na própria avaliação?** A maioria dos times avalia a saída da IA com outra IA
   ("LLM-as-a-judge"), e ninguém verifica quantas vezes esse juiz erra.

O Assay é um laboratório de avaliação de assistentes de IA para código. Ele coloca versões
concorrentes de um pipeline de IA para trabalhar sobre um repositório real e avalia o resultado de
três formas independentes. Como código pode ser **executado**, uma dessas formas é a verdade
objetiva, e isso permite medir o quanto as outras duas são confiáveis.

**Tese: quem testa o testador?** A execução dá a verdade. Juízes LLM e votos humanos são comparados
com ela, e assim você descobre em qual juiz confiar, para quê, e a que custo.

### Por que não usar só o Claude Code?

O Claude Code (ou o Copilot) **gera** testes. O Assay **mede** testes, de qualquer gerador.
Os dois não competem. O Claude Code pode até ser um dos concorrentes avaliados no Assay.

| Pergunta | Só com o Claude Code | Com o Assay |
| -------- | -------------------- | ----------- |
| Os testes gerados são bons? | "Passaram e parecem bons" | Mutation score: quantos bugs eles realmente pegam |
| Qual ferramenta ou modelo a empresa deve adotar para 200 devs? | Opinião, demo bonita | Comparação com números no código da empresa, com custo por ponto |
| O modelo novo ou o prompt novo piorou algo? | Ninguém percebe | O quality gate no CI reprova o PR |
| Dá para usar IA para avaliar IA? | Não se sabe | Taxa de aprovação falsa de cada juiz, medida contra a execução |

Para um dev sozinho num projeto, o Claude Code basta. O Assay é para quem precisa **decidir e
provar**: times, líderes técnicos, QA, e quem coloca IA em produção.

### O que o Assay não é

- Não é um framework de avaliação novo. Ragas, DeepEval e Langfuse são *usados*, não reconstruídos.
- Não é um assistente de código. Ele avalia assistentes.
- Não é uma CLI. O produto é o dashboard web. A única entrada sem tela é o quality gate do CI, que
  chama o mesmo motor que o dashboard usa.

## 2. Conceitos (o vocabulário do projeto)

| Termo | Significado | Exemplo |
| ----- | ----------- | ------- |
| **Repositório-alvo** | O código onde a IA trabalha | `tiendita`, o backend fictício de uma loja espanhola (frete, cupons, IVA de 21%, parcelamento) |
| **Tipo de tarefa** | Um tipo de trabalho dado à IA. É um plugin. | *Gerar testes unitários* (o primeiro). Depois *refatorar/migrar*, *explicar*, *text-to-SQL* |
| **Versão do pipeline** | Um concorrente: modelo + prompt + estratégia de busca | `v1` só prompt, `v2` RAG com Tree-sitter, `v3` RAG + modelo forte, `v4` modelo pequeno com fine-tuning |
| **Golden dataset** | O gabarito curado e versionado: a suíte de regressão da IA | 40 funções, cada uma com contexto esperado, comportamentos obrigatórios e mutantes conhecidos |
| **Verificador** | Avaliação objetiva e determinística, por execução | Taxa de aprovação no pytest, cobertura, mutation score |
| **Juiz** | Um LLM que dá nota à saída seguindo uma rubrica | Llama 8B local, um modelo via OpenRouter |
| **Voto humano** | Uma pessoa escolhe a melhor de duas saídas anônimas | A/B cego, no estilo do Gemini |
| **Meta-avaliação** | Avaliar os avaliadores contra o verificador | "O Juiz A aprovou 18% de testes que não pegam nenhum bug" |
| **Experimento** | Versão do golden dataset × versões do pipeline × juízes | "Experimento #12" |
| **Execução (run)** | Uma rodada de um experimento, guardada para sempre | Notas, traces, custos, artefatos |

## 3. Componentes

```
                ┌──────────────────────── Dashboard React (Vite + TS) ─────────────────────────┐
                │ Repositórios · Golden dataset · Modelos · Experimentos · Resultados ·        │
                │ Confiabilidade dos juízes · Avaliação humana · Custos                         │
                └───────────────────────────────┬──────────────────────────────────────────────┘
                                                │ REST + Server-Sent Events (progresso ao vivo)
┌───────────────────────────────────────────────▼──────────────────────────────────────────────┐
│ Backend FastAPI                                                                               │
│                                                                                               │
│  indexer/      Tree-sitter → símbolos + grafo de chamadas → embeddings → pgvector             │
│  retrieval/    busca vetorial + expansão pelo grafo (interface de retriever do LangChain)     │
│  providers/    LiteLLM: OpenRouter (grátis e pago), Ollama (local). Cache de respostas.       │
│  pipelines/    versões do pipeline como configuração (modelo, prompt, estratégia de busca)    │
│  tasks/        plugins de tipo de tarefa: monta o prompt, interpreta a saída, define a         │
│                verificação                                                                    │
│  verify/       sandbox: pytest, coverage e mutmut num container Docker descartável            │
│  judges/       nota por rubrica, troca de posição A/B, saída estruturada                      │
│  metaeval/     juiz vs verificador, juiz vs juiz, humano vs juiz                              │
│  golden/       geração sintética (Ragas/DeepEval), estado de revisão, versões                 │
│  experiments/  fila de jobs, orquestração, estimativa de custo, cancelamento                  │
│  tracing/      spans do Langfuse para cada etapa                                              │
└───────┬───────────────────────┬───────────────────────────┬──────────────────────────────────┘
        │                       │                           │
  PostgreSQL + pgvector    Sandbox Docker            Langfuse (self-hosted)
  (vetores, datasets,      (um container por         (traces, latência,
   execuções, notas, votos) verificação, sem rede)    tokens, custo)
        │
  Ollama no PC (RTX 5070, 8 GB de VRAM) · OpenRouter via HTTPS
```

Tudo começa com um duplo clique (`start.bat` → `docker compose up` + abre o navegador).
O único pré-requisito é o Docker Desktop.

## 4. Um experimento, do começo ao fim

Exemplo: *gerar testes para `aplicar_descuento(pedido, cupon)` no `tiendita`*.

1. **Indexar (uma vez por versão do repositório).** O Tree-sitter lê cada arquivo Python. Cada
   função e cada classe viram um "pedaço" (chunk) com metadados: arquivo, linhas, assinatura,
   docstring e as funções que ela chama (`validar_cupon`, `calcular_subtotal`). Os chunks viram
   embeddings localmente (`sentence-transformers`) e vão para o pgvector. O grafo de chamadas vira
   linhas numa tabela.
2. **Buscar** (só nas versões com RAG). A busca vetorial encontra código parecido. Depois, o grafo de
   chamadas acrescenta as funções que o alvo chama e um arquivo de teste existente como exemplo de
   estilo. A busca vetorial pura perde as dependências cujo texto não é "parecido", e essa diferença
   é um dos experimentos.
3. **Gerar.** Cada versão do pipeline monta o seu prompt e chama o seu modelo pelo LiteLLM. Chamadas
   idênticas saem do cache (chave: modelo + hash do prompt + parâmetros).
4. **Verificar (a verdade).** O arquivo de testes gerado é copiado junto com o repositório para um
   container novo (sem rede, com limite de CPU e de tempo) e executado:
   - *taxa de aprovação*: os testes rodam e passam no código correto?
   - *cobertura*: quais linhas e ramificações eles executam?
   - *mutation score*: o mutmut injeta bugs (`>=` vira `>`, `0.21` vira `0.0`). Se a suíte continua
     passando, ela não percebeu o bug. Nota = mutantes mortos / total de mutantes.
   Rodar código gerado por IA direto no PC seria inseguro. O container é a barreira de segurança.
5. **Qualidade da busca.** O Ragas compara os ids dos chunks buscados com o contexto esperado do
   item do golden dataset (context precision e context recall). É o uso para o qual o Ragas foi feito.
6. **Julgar.** Cada juiz dá nota de 1 a 5 aos testes, seguindo uma rubrica (casos de borda, asserções
   que verificam comportamento, legibilidade), e devolve um JSON estruturado com a justificativa. Em
   comparações A/B, a pergunta é feita duas vezes com a ordem trocada, para medir o viés de posição.
7. **Meta-avaliar.** As notas dos juízes são comparadas com o verificador: correlação com o mutation
   score, *taxa de aprovação falsa* (juiz dá ≥ 4, mutation score < 40%), concordância entre juízes
   (kappa de Cohen), viés de posição, e o mesmo contra os votos humanos.
8. **Guardar e mostrar.** Cada número fica guardado com a execução, a versão do golden dataset e a
   configuração do pipeline. Qualquer resultado pode ser reproduzido e explicado.

## 5. O golden dataset

O gabarito contra o qual toda versão é medida. Funciona como uma suíte de regressão em QA: ele fica
fixo enquanto a IA muda, e uma queda na nota significa que a mudança piorou algo.

Cada item:

```yaml
id: tiendita-aplicar_descuento
target: tiendita/precios.py::aplicar_descuento
expected_context: [tiendita/cupones.py::validar_cupon, tiendita/precios.py::calcular_subtotal]
behaviours:              # o que uma boa suíte de testes precisa exercitar
  - cupom vencido é rejeitado
  - total do pedido exatamente no limite de 100 €
  - cupom percentual nunca deixa o total abaixo de zero
known_mutants: 14        # gerados uma vez e congelados junto com o item
reference_tests: tests/golden/test_aplicar_descuento.py   # escritos por um humano: o teto
status: approved         # draft → in_review → approved | rejected
```

- **Criação:** os synthesizers do Ragas ou do DeepEval propõem itens-rascunho a partir do código
  indexado. Um humano revisa cada um no dashboard e aprova, edita ou rejeita. É essa revisão que
  torna o dataset "golden".
- **Versões:** aprovar mudanças cria uma nova versão do dataset (v1.0, v1.1…). Cada execução
  registra qual versão usou. A UI avisa quando você compara execuções de versões diferentes.
- **Conjunto de calibração dos juízes:** como o verificador sabe a verdade, cada execução gera
  exemplos rotulados ("esta saída mata 9 de 14 mutantes"). Esses exemplos formam um segundo golden
  set, usado para ranquear os juízes.
- **Proteção contra contaminação:** os dados de fine-tuning (fase 8) vêm de funções *fora* do golden
  dataset. Assim o modelo com fine-tuning nunca treina com as questões da prova.

## 6. Camadas de avaliação e por que são três

| Camada | Ponto forte | Ponto fraco | Custo |
| ------ | ----------- | ----------- | ----- |
| **Verificador** (execução) | Objetivo, reproduzível | Só mede o que pode ser executado. Não diz nada sobre legibilidade | Tempo de CPU, grátis |
| **Juízes LLM** | Lê intenção, estilo, raciocínio sobre casos de borda | Tem vieses (posição, tamanho, tom confiante) e pode ser enganado | Tokens |
| **Humanos** | Preferência real, pega o que a rubrica não pega | Lento, poucos votos, inconsistente | Tempo |

O verificador é a referência, e os juízes e os humanos são medidos contra ele. Os achados mais
interessantes estão onde os juízes discordam do verificador. Exemplo: testes com bons nomes e
comentários, mas asserções fracas, recebem nota alta do juiz e mutation score baixo.

## 7. Avaliação humana

- **Voto cego A/B:** o dashboard mostra duas saídas da mesma tarefa como "A" e "B", sem o nome das
  versões e com o lado sorteado. Opções: A é melhor, B é melhor, empate, as duas ruins, mais um
  comentário opcional.
- **Agregação:** taxa de vitória por pipeline com intervalo de confiança (Wilson). Com votos
  suficientes, um ranking Bradley-Terry.
- **Usos:** (1) ranquear pipelines pela preferência humana, (2) medir a concordância entre juiz e
  humano, (3) votos "as duas ruins" e comentários viram candidatos a item do golden dataset.
- **Controle de viés:** o sorteio do lado fica registrado, e o mesmo par nunca é mostrado duas vezes
  à mesma pessoa.

## 8. Modelos e provedores

- **Uma interface, vários provedores:** o LiteLLM fala a API da OpenAI com OpenRouter, Ollama e
  provedores diretos. Um modelo é uma linha no banco, editada pela tela *Modelos*, nunca no código.
- **Grátis primeiro:** modelos `:free` do OpenRouter (com limite de requisições) e modelos locais do
  Ollama (sem limite; modelos de 7–8B cabem com folga em 8 GB de VRAM). A tela *Modelos* tem o filtro
  "só gratuitos" e o botão "Testar conexão". Modelos pagos são opcionais, escolhidos por experimento.
- **Segredos:** as chaves de API ficam num `.env` local (no gitignore), nunca no banco nem no
  repositório. A UI mostra se uma chave está configurada, nunca a chave.
- **Testes determinísticos:** um `FakeProvider` devolve respostas prontas, e a suíte de testes nunca
  chama a rede (o mesmo padrão do `VisionProvider` do qa-visual).

## 9. Controle de custo

- **Estimativa antes de rodar:** itens × versões × juízes × tokens médios × preço, mostrado antes do
  botão "Rodar". Modelos gratuitos mostram 0.
- **Cache:** a mesma chamada nunca é paga duas vezes. Rodar de novo um experimento mudando só os
  juízes reaproveita todas as gerações.
- **Teto de orçamento por experimento:** a execução para com uma mensagem clara quando chega no teto.
- **Custo por ponto:** a tela de resultados mostra o "custo por ponto de mutation score", o número que
  um gerente precisa para escolher entre um pipeline barato e um caro.

## 10. Observabilidade

Cada etapa (buscar, gerar, verificar, julgar) é um span no **Langfuse**, com entradas, saídas,
latência, tokens e custo. O Langfuse é open source e roda no mesmo `docker compose`, sem limite de
traces, o que combina com o objetivo de ser gratuito. Os conceitos (traces, spans, datasets, scores)
são os mesmos do LangSmith, que muitas vagas citam. A decisão D-3 abaixo deixa essa porta aberta.

**Langfuse não é LangChain.** O LangChain *constrói* o pipeline (busca, prompt, chamada do modelo).
O Langfuse *observa* o pipeline rodando e registra o que aconteceu. São de empresas diferentes. O
LangSmith é o equivalente do Langfuse feito pela empresa do LangChain.

## 11. Quality gate no CI

Uma GitHub Action roda um experimento *smoke* pequeno (cerca de 10 itens do golden dataset, modelos
gratuitos, com cache) em todo pull request que muda um prompt, um pipeline ou o código de busca.
Mesmo motor, entrada sem tela, resultado em JSON:

| Código de saída | Significado |
| --------------- | ----------- |
| 0 | Nenhuma métrica caiu além da tolerância |
| 1 | Regressão: uma métrica caiu (por exemplo, mutation score −5 pontos) |
| 3 | Erro da ferramenta ou de configuração |

A Action comenta no PR a tabela de comparação e o link da execução. Os códigos seguem a convenção do
qa-visual.

## 12. Modelo de dados (PostgreSQL)

```
repository(id, name, git_sha, indexed_at)
symbol(id, repository_id, path, name, kind, start_line, end_line, signature, docstring, embedding vector)
call_edge(caller_id, callee_id)
golden_dataset(id, name, version, created_at)
golden_item(id, dataset_id, target_symbol_id, expected_context[], behaviours jsonb, status, reviewer_note)
model(id, provider, name, is_free, price_in, price_out, enabled)
pipeline_version(id, name, model_id, prompt_template, retrieval jsonb)
judge(id, model_id, rubric_version)
experiment(id, dataset_id, pipeline_ids[], judge_ids[], budget, created_at)
run(id, experiment_id, status, started_at, finished_at, cost, trace_id)
generation(id, run_id, item_id, pipeline_id, output, tokens, cost, cached, latency_ms)
verification(generation_id, passed, pass_rate, coverage, mutants_total, mutants_killed, survivors jsonb, log)
retrieval_score(generation_id, context_precision, context_recall)
judgement(id, generation_id, judge_id, score, reason, position, raw jsonb)
human_vote(id, item_id, generation_a, generation_b, shown_left, choice, comment, voter, created_at)
llm_cache(key, response, created_at)
```

## 13. Escolhas técnicas (e a resposta para a entrevista)

| Área | Escolha | Por quê | Alternativa considerada |
| ---- | ------- | ------- | ----------------------- |
| Entendimento de código | **Tree-sitter** (`py-tree-sitter`) | Rápido, tolera código quebrado, muitas linguagens, usado pelo GitHub e por editores | `ast` do Python (só Python, falha com código quebrado) |
| Banco vetorial | **PostgreSQL + pgvector** | Um banco só para vetores *e* resultados. Postgres está em toda parte | Qdrant, Chroma (mais um serviço) |
| Embeddings | **sentence-transformers** (local) | Grátis, offline, bom o bastante para busca de código | APIs de embedding pagas |
| Orquestração | **LangChain** (retriever, templates de prompt) | Padrão de mercado, troca de estratégia de busca limpa | Python puro, LlamaIndex |
| Métricas de RAG | **Ragas** | Feito para medir qualidade de busca | DeepEval |
| Dados sintéticos | **Synthesizer do Ragas / DeepEval** | Gera rascunhos de itens, o humano aprova | Só itens escritos à mão |
| Acesso a modelos | **LiteLLM** → OpenRouter + Ollama | Uma API, grátis e pago, local e remoto | O SDK de cada provedor |
| Verificação | **pytest, coverage.py, mutmut** no **Docker** | Verdade objetiva, isolamento | cosmic-ray |
| Tracing | **Langfuse** (self-hosted) | Open source, grátis, sem limites | LangSmith |
| Backend | **FastAPI**, SQLAlchemy, Pydantic | Assíncrono, tipado, documentação automática | Django |
| Frontend | **React + Vite + TypeScript**, TanStack Query, Recharts, Tailwind | Rápido, tipado, bons gráficos | Next.js (desnecessário, sem SSR) |
| Fine-tuning | **Unsloth + LoRA/QLoRA** no WSL2, servido pelo Ollama | Cabe em 8 GB de VRAM para modelos de 1,5–3B | API de fine-tuning da OpenAI (paga, fechada) |

## 14. Segurança

- Código gerado por IA só roda dentro do container sandbox: sem rede, cópia do repositório somente
  leitura, limites de CPU, memória e tempo, destruído depois de cada execução.
- Chaves de API só no `.env`. Os traces do Langfuse nunca contêm chaves.
- O dashboard escuta só em `127.0.0.1`.

## 15. Relação com o qa-visual

O qa-visual (repositório separado) tem a mesma filosofia: regras determinísticas decidem, a IA só
aconselha. Os cenários de demonstração dele (`demo_app/scenarios.yaml`) já são um golden set rotulado:
cada cenário tem um defeito esperado conhecido.

**Integração (opcional, tardia):** um segundo tipo de tarefa, *revisão visual*. O sistema avaliado é
um modelo de visão olhando screenshots do qa-visual, e as regras determinísticas do qa-visual são o
verificador. O Assay responde então "qual modelo de visão percebe texto cortado ou contraste baixo, e
quantas vezes inventa um defeito?" Mesma tese, outro domínio. Os repositórios continuam separados, e
o Assay importa os resultados exportados do qa-visual, não o código.

**Antes de integrar:** fazer uma avaliação técnica do qa-visual e os ajustes necessários (pedido do
mantenedor). Ver a fase P9 do roadmap.

## 16. Decisões em aberto

| Id | Questão | Tendência |
| -- | ------- | --------- |
| D-1 | Nome do projeto | "Assay" provisório. O mantenedor não gostou e vai trocar depois |
| D-2 | Idioma dos documentos e da UI | Português agora, depois espanhol (o idioma nativo do portfólio) e inglês. UI com seletor de idioma |
| D-3 | Langfuse ou LangSmith | Langfuse self-hosted. Adicionar um exportador LangSmith só se uma vaga alvo exigir |
| D-4 | Fila de jobs | Fila asyncio no próprio processo (como no qa-visual). Separar num worker só se precisar |
| D-5 | Segundo tipo de tarefa depois da geração de testes | Refatoração/migração com testes diferenciais, ou revisão visual (qa-visual) |
| D-6 | Claude Code como concorrente | Avaliar o Claude Code em modo headless como mais uma "versão" (ver P9) |
