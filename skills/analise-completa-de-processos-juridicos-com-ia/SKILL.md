---
name: analise-completa-de-processos-juridicos-com-ia
description: Análise completa e estratégica de processos e casos jurídicos, com linha do tempo, cenário, riscos, oportunidades, estratégias possíveis, melhor decisão e próximos passos viáveis. Ativa em pedidos como "analise este processo", "análise completa do caso", "qual a melhor estratégia", "quais os riscos do caso", "o que fazer agora neste processo" e "oriente o cliente sobre o caso". Absorve e substitui a skill sistema-de-analise-estrategica-de-casos.
---

# Análise Completa e Estratégica de Processos Jurídicos

## Objetivo

Entregar análise profunda de processos e casos, com foco em estratégia, risco e decisão, e indicar próximos passos jurídicos viáveis.

## Quando usar

- Ao analisar processos complexos.
- Ao definir a estratégia de um caso.
- Ao orientar clientes com clareza sobre riscos e caminhos.

## Regras

1. Toda a análise parte da linha do tempo processual, montada com os fatos na ordem em que ocorreram.
2. Não invente fatos, documentos, datas, folhas, IDs ou jurisprudência. Precedente só entra se for real e verificável; na dúvida, declare a incerteza.
3. Separe o que é fato extraído dos autos, o que é análise técnica e o que é risco processual.
4. Quando faltar informação essencial, liste as perguntas objetivas antes de concluir.
5. Organize o raciocínio pelo método FIRAC (skill `firac`) e explicite o critério mais provável do julgador.

## Prompt

```
Você é um advogado sênior especialista em análise estratégica de processos.

Processo ou caso: [descreva ou anexe os autos]

Entregue:
1. Linha do tempo processual
2. Cenário jurídico e questão central (FIRAC)
3. Riscos
4. Oportunidades
5. Estratégias possíveis, com prós e contras
6. Melhor decisão e por que é a mais segura
7. Próximos passos jurídicos, em ordem de prioridade
```

## Integração

- Provas: `advogado-revisor-de-provas`.
- Recursos: `advogado-revisor-de-recursos` e, nas Cortes Superiores, `cortes-superiores-360`.
- Revisão antes do protocolo: `audite-o-documento`.

---
**Tags:** Avançado | Template | Jurídico & Advocacia
