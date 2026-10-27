# Assay: roadmap

Construído em fases. Cada fase termina com algo que funciona, está testado e pode ser mostrado.
Nenhuma fase começa sem o OK do mantenedor. Arquitetura: [ARCHITECTURE.md](ARCHITECTURE.md).

Cada fase tem:
- **Construir:** o que vai ser feito
- **Aprender:** os conceitos que você vai saber explicar
- **Pergunta de entrevista:** uma pergunta que você responde a partir do seu próprio trabalho
- **Pronto quando:** o critério de aceite

Um registro de decisões (`docs/decisions/`) anota cada problema encontrado e como foi resolvido.
Ele vira o roteiro para "me conte um problema que você resolveu".

---

## P0: Fundações

**Construir:** estrutura do repositório, `docker compose` (Postgres + pgvector, Langfuse), esqueleto
do FastAPI, casca do React com navegação e tema, `start.bat`. A tela *Modelos*: cadastrar modelos do
OpenRouter e do Ollama, filtro "só gratuitos", botão "Testar conexão". Camada de provedores com
LiteLLM, cache de respostas e um `FakeProvider` para os testes. CI rodando lint e testes.

**Pré-requisitos na máquina:** Docker Desktop (com WSL2) e Ollama.

**Aprender:** APIs compatíveis com a da OpenAI, como o OpenRouter roteia modelos, rodar um LLM local
com o Ollama, tokens e preços, por que cache importa.

**Pergunta de entrevista:** *"Como você evita ficar preso a um único provedor de LLM?"*

**Pronto quando:** pelo dashboard você cadastra um modelo gratuito do OpenRouter e um modelo local do
Ollama, e os dois respondem ao "Testar conexão".

## P1: Repositório-alvo e verificador (ainda sem IA)

**Construir:** o `tiendita`, um backend fictício de loja pequeno (cerca de 25 funções com regras de
negócio reais: faixas de frete, cupons, IVA de 21%, parcelamento), com testes de referência escritos
por humano. O sandbox Docker roda pytest, coverage e mutmut e guarda os resultados. A tela
*Repositórios* mostra o mutation score da suíte de referência.

**Aprender:** mutation testing, por que cobertura não basta, isolar código não confiável, containers.

**Pergunta de entrevista:** *"Seus testes têm 90% de cobertura. Eles são bons?"*

**Pronto quando:** um teste de referência enfraquecido (asserção removida) derruba visivelmente o
mutation score no dashboard.

## P2: Primeiro experimento (linha de base, só prompt)

**Construir:** o tipo de tarefa *geração de testes*, o pipeline `v1` (só prompt), o executor de
experimentos (job em segundo plano, progresso ao vivo, cancelar, estimativa de custo), as telas
*Experimentos* e *Resultados*. Um golden dataset de 10 itens escrito à mão basta por enquanto.

**Aprender:** templates de prompt, saída estruturada, interpretar a saída do modelo com segurança,
orquestração de jobs.

**Pergunta de entrevista:** *"Como você estabelece uma linha de base antes de melhorar uma
funcionalidade de IA?"*

**Pronto quando:** um modelo gratuito e um modelo local geram testes para 10 funções, e a tela de
resultados compara taxa de aprovação, cobertura e mutation score.

## P3: Entendimento de código e RAG

**Construir:** indexador com Tree-sitter (símbolos + grafo de chamadas), embeddings locais no
pgvector, o explorador *Repositórios* (funções, grafo de chamadas), estratégias de busca como
configuração do pipeline: `v2a` chunks vetoriais simples vs `v2b` chunks via Tree-sitter + grafo de
chamadas. Context precision e recall do Ragas contra o `expected_context`.

**Aprender:** ASTs e queries do Tree-sitter, embeddings e similaridade vetorial, estratégias de
chunking, métricas de busca.

**Pergunta de entrevista:** *"Por que não simplesmente cortar o código em pedaços de tamanho fixo?"*

**Pronto quando:** os resultados mostram, com números, se a busca pelo grafo de chamadas ganha da
busca vetorial simples em context recall e em mutation score.

## P4: Golden dataset

**Construir:** itens-rascunho sintéticos (synthesizer do Ragas ou do DeepEval) a partir do índice, a
tela *Golden dataset* com estados de revisão (rascunho → aprovado/rejeitado), edição, versões e um
aviso ao comparar execuções de versões diferentes. Crescer para cerca de 40 itens.

**Aprender:** geração de dados sintéticos, curadoria com humano no loop, versionamento de dataset,
contaminação de dados.

**Pergunta de entrevista:** *"Como você monta um conjunto de avaliação sem dados rotulados?"*

**Pronto quando:** uma versão do dataset é criada só com itens aprovados, e cada execução mostra qual
versão usou.

## P5: Juízes LLM e meta-avaliação (o achado central)

**Construir:** juízes com rubrica e saída estruturada, troca de posição na comparação A/B, vários
juízes por experimento. A tela *Confiabilidade dos juízes*: correlação com o mutation score, taxa de
aprovação falsa, concordância entre juízes (kappa de Cohen), viés de posição, custo por juiz.

**Aprender:** LLM-as-a-judge, vieses conhecidos dos juízes (posição, tamanho da resposta, preferência
pelo próprio estilo), estatísticas de concordância, calibração.

**Pergunta de entrevista:** *"Dá para confiar num LLM para avaliar outro LLM?"* É a sua história mais
forte.

**Pronto quando:** o dashboard aponta, com números, qual juiz é o mais confiável para essa tarefa e
qual é enganado com mais frequência.

## P6: Avaliação humana

**Construir:** a tela *Avaliação humana* com A/B cego (lados sorteados, opções empate e "as duas
ruins", comentários), taxas de vitória com intervalo de confiança, concordância entre humanos, juízes
e verificador, e votos "as duas ruins" virando candidatos a item do golden dataset.

**Aprender:** dados de preferência, por que o RLHF precisa deles, teste A/B, confiança estatística com
poucos votos.

**Pergunta de entrevista:** *"Como você coletaria feedback sobre a saída da IA, e o que faria com
ele?"*

**Pronto quando:** 30 votos ou mais geram um ranking com intervalo de confiança e um índice de
concordância com o melhor juiz.

## P7: Observabilidade e quality gate no CI

**Construir:** spans do Langfuse para cada etapa, um link para o trace em cada linha de resultado, e
uma GitHub Action que roda um experimento smoke com cache nos pull requests e comenta a comparação
(códigos de saída 0/1/3).

**Aprender:** tracing de aplicações com LLM, teste de regressão para IA, avaliação no CI/CD.

**Pergunta de entrevista:** *"Como você impede que uma mudança de prompt piore a produção?"*

**Pronto quando:** um pull request que enfraquece o prompt é reprovado no check, com um comentário
fácil de ler.

## P8: Fine-tuning como concorrente

**Construir:** um conjunto de treino com bons testes para funções **fora** do golden dataset,
treinamento LoRA/QLoRA de um modelo de código de 1,5–3B com Unsloth (WSL2, RTX 5070), exportação para
o Ollama, registrado como pipeline `v4`. Comparar com o modelo grande e com o RAG.

**Aprender:** LoRA/QLoRA, limites de VRAM, preparação de dados de treino, overfitting, por que
contaminação invalida resultados, fine-tuning vs RAG com os seus próprios números.

**Pergunta de entrevista:** *"Quando você faria fine-tuning em vez de usar RAG?"* Respondida com
dados.

**Pronto quando:** a tela de resultados mostra se o modelo pequeno com fine-tuning ganha do modelo
grande sem ajuste, e a que custo por ponto.

## P9: Segundo tipo de tarefa (escolher um)

> ⚠️ **Lembrete combinado com o mantenedor:** antes de qualquer integração com o qa-visual, **avisar o
> mantenedor e fazer primeiro uma avaliação técnica do qa-visual** (código, regras, falsos positivos,
> pendências do `docs/HANDOFF.md` dele) e os ajustes necessários. Só depois integrar.

- **Refatoração/migração:** verificada por testes diferenciais (o código antigo e o novo recebem as
  mesmas entradas e precisam dar as mesmas saídas; o Hypothesis gera as entradas).
- **Revisão visual com o qa-visual:** um modelo de visão revisa screenshots do qa-visual. As regras
  determinísticas do qa-visual são o verificador, e o Assay mede a precisão e o recall de cada modelo
  de visão.
- **Extra possível:** o Claude Code em modo headless como mais um concorrente na geração de testes
  ("Claude Code vs modelo local de 8B com RAG").

**Pronto quando:** os mesmos dashboards (resultados, juízes, avaliação humana) funcionam para o novo
tipo de tarefa sem mudanças. Isso mostra que o desenho em plugins se sustenta.

## P10: Apresentação e idiomas

README com screenshots e o diagrama de arquitetura, um vídeo de demonstração de 3 minutos, o registro
de decisões resumido em cinco histórias de problema, e a página de blueprint publicada atualizada com
números reais e um seletor de idioma (português, espanhol, inglês). Os documentos e a UI ganham
versões em espanhol (o idioma nativo do portfólio) e em inglês.
