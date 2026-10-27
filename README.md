# Assay (nome provisório)

**Quem testa o testador?** Um laboratório de avaliação de assistentes de IA para código.

O Assay coloca versões concorrentes de um pipeline de IA (modelos, prompts, RAG, fine-tuning) para
gerar testes sobre um repositório real e avalia o resultado de três formas:

- **Verificador:** executa os testes num sandbox Docker (pytest, coverage, mutation testing). É a verdade objetiva.
- **Juízes LLM:** modelos que dão nota seguindo uma rubrica.
- **Humanos:** voto cego A/B.

Como a execução dá a verdade, o Assay mede o quanto os juízes LLM e os votos humanos são confiáveis.

> **Status:** fase de desenho. Nada construído ainda. Próxima fase: P0 (Fundações).

## Documentos

- [Arquitetura](docs/ARCHITECTURE.md): problema, componentes, fluxo, golden dataset, escolhas técnicas
- [Roadmap](docs/ROADMAP.md): fases P0 a P10, com o que se aprende em cada uma
- [Blueprint visual](https://claude.ai/artifact/68wsH3M6Sx3m2wnMFdJPrE): diagrama de fluxo e esboço das telas (privado)
- [contexto_ideia.md](contexto_ideia.md): a conversa original que deu origem à ideia (contém erros, já corrigidos na arquitetura)

## Stack planejada

Tree-sitter · PostgreSQL + pgvector · LangChain · Ragas · DeepEval · LiteLLM (OpenRouter + Ollama) ·
pytest · mutmut · Docker · Langfuse · FastAPI · React + TypeScript · Unsloth/LoRA · GitHub Actions
