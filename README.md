# study

Assistente de estudos para o **Concurso Público nº 4/2026 da Prefeitura de Curitiba** (banca Fundação FAFIPA, prova objetiva em 13/12/2026).

## O que tem aqui

| Caminho | O que é |
|---|---|
| `index.html` | O app completo em um único arquivo. É o que abre em https://lianmiguel666-stack.github.io/Study/ |
| `src/artifact.html` | A mesma página no formato publicado no claude.ai (sem `<head>`, que o claude.ai acrescenta). |
| `docs/edital.md` | Resumo do edital: cargos, distribuição das questões, conteúdo e datas. |
| `automacao/questoes-do-dia.md` | Instruções da tarefa agendada que cria as questões do dia. |

## Funcionalidades

- **Questões**: banco de questões revisadas por área e geração de questões novas no estilo FAFIPA (5 alternativas), com correção comentada.
- **Simulado**: mini (10) ou completo (40 questões, 4 h), com nota de 0 a 100 e a linha de corte de 60 pontos.
- **Podcast**: episódios de revisão com dois apresentadores. Usa a voz do Claude quando disponível e, senão, a voz do próprio aparelho.
- **Questões do dia**: rodada diária gravada por uma tarefa agendada.
- **Desempenho**: acertos por área e caderno de erros.

## Onde funciona cada parte

A versão hospedada no claude.ai (https://claude.ai/artifact/GyRPEemxcrMUk5oeiwAQyK) tem tudo, porque recebe as capacidades `sample` (IA), `tts` (voz), `db` e `user`.

No link do GitHub Pages (ou abrindo `index.html` direto), funcionam o banco de 40 questões, o simulado montado com o banco, os episódios prontos com a voz do aparelho e o desempenho salvo no navegador. Os botões que dependem de IA (gerar questões, criar episódios, questões do dia) ficam escondidos ali e só aparecem na versão do claude.ai.
