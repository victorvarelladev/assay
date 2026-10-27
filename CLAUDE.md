# Assay (nome provisório)

Laboratório de avaliação de assistentes de IA para código. Projeto de portfólio do mantenedor para
vagas de AI Engineer na Espanha. **Leia primeiro:** `docs/ARCHITECTURE.md` e `docs/ROADMAP.md`.

## Estado atual
- Desenho aprovado em 27/10/2026. **Nada construído ainda.** A próxima fase é a **P0 (Fundações)**.
- O mantenedor ainda **não tem Docker Desktop nem Ollama instalados**. Isso é o primeiro passo da P0:
  pergunte se ele quer instalar sozinho ou se você faz por ele (winget), e avise que o Docker Desktop
  precisa do WSL2 e talvez de um reinício.
- Página visual do projeto (não altere sem pedido; sempre publique no mesmo link):
  https://claude.ai/artifact/68wsH3M6Sx3m2wnMFdJPrE. Ela está em inglês. No futuro vai ganhar um
  seletor de idioma PT/ES/EN.
- `contexto_ideia.md` é a conversa original com outra IA que deu origem à ideia. Tem erros, que já
  foram corrigidos na arquitetura.

## Como trabalhar com o mantenedor
- Conversa em **português (pt-BR)**, direta e didática. Ele usa ditado por voz, então espere termos
  trocados ("Haggas"/"Vagas" = Ragas, "Fani Dani" = fine-tuning, "Reggae" = RAG, "açaí" = Assay).
- Background em QA e Python, também conhece React. O objetivo é **dominar e conseguir explicar** cada
  conceito. Explique o porquê das escolhas, não só o código.
- **Nada de CLI para ele.** Tudo que ele precisa fazer tem que ser possível pela interface (ou com um
  duplo clique em `start.bat`). A UI precisa ser bonita e fácil de usar.
- Trabalhe **por fases e por partes**. Não comece uma fase nova sem o OK dele.
- Registre cada problema relevante e a solução em `docs/decisions/`, que serve de roteiro para as
  entrevistas.
- Integre ferramentas existentes (Ragas, DeepEval, Langfuse, LangChain). Não as reconstrua.
- Grátis primeiro: modelos `:free` do OpenRouter e Ollama local. Pagos só quando ele escolher.

## Idiomas
- Documentos: **português agora**. Depois espanhol (o idioma nativo do portfólio) e inglês. Termos
  técnicos sem tradução boa ficam no original.
- Código (nomes, comentários) em inglês. O repositório-alvo de exemplo `tiendita` usa nomes em
  espanhol de propósito.

## Lembretes combinados
- **Ao chegar na P9:** avisar o mantenedor e **avaliar o qa-visual** antes de integrá-lo
  (`C:\Users\victo\Documents\ELVEN-Labs\QA - Pantalha Analisys\qa-visual`, ler o `docs/HANDOFF.md`
  dele). Só integrar depois dos ajustes.

## Máquina
Windows 11, Ryzen AI 7 350, 32 GB de RAM, RTX 5070 Laptop (8 GB de VRAM).
