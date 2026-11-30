---
name: sistema-de-analise-estrategica-de-casos
description: "Eleva a análise jurídica com foco em estratégia, risco e decisão. Inclui o módulo penal com 20 comandos revisados: triagem de caso criminal novo, calculadora de prescrição, simulador de dosimetria, linha do tempo dos fatos, mapa de teses defensivas, visão do MP, teses em tráfico, crimes patrimoniais, arma de fogo, estelionato e golpes digitais, violência doméstica e trânsito, cabimento de acordos, negociação de ANPP, JECRIM, preparação do interrogatório, roteiro de audiência, banco de perguntas, plenário do júri, sustentação oral e simulador de audiência. Ative em pedidos como 'analise a estratégia', 'quais teses tenho', 'calcule a prescrição', 'simule a pena', 'cabe ANPP', 'prepare a audiência' ou quando o usuário chamar um comando 'penal:NN-...'."
---

# Sistema de Análise Estratégica de Casos

## Objetivo

Elevar o nível da análise jurídica, focando em estratégia, risco e decisão.

## Roteamento

1. **Matéria penal**: use `references/penal-estrategia-acordos-audiencia.md` (comandos `penal:50` a `penal:69`) e as fontes de `references/penal-fontes-de-partida.md`.
2. **Demais matérias**: use o prompt genérico abaixo.

### Sequência recomendada para caso criminal novo

```text
penal:50 triagem → penal:53 linha do tempo → penal:51 prescrição → penal:61 acordos
→ penal:54 mapa de teses → penal:55 visão do MP → peça (skill sistema-de-criacao-de-peticoes-e-recursos)
```

Teses por matéria: `penal:56` (drogas), `penal:57` (patrimoniais e arma), `penal:58` (estelionato e golpes digitais), `penal:59` (violência doméstica), `penal:60` (trânsito).

Audiência e plenário: `penal:64` (interrogatório), `penal:65` (roteiro), `penal:66` (perguntas), `penal:67` (júri), `penal:68` (sustentação oral), `penal:69` (simulação).

Cálculos de prescrição e dosimetria são estimativas: mostre a memória de cálculo e avise que as datas devem ser conferidas em calculadora própria.

## Prompt genérico (demais matérias)

```
Você é um advogado estratégico sênior.

Caso: [descreva, com a linha do tempo processual]

Entregue:
1. Cenário jurídico em FIRAC analítico (skill firac)
2. Critério provável do julgador
3. Estratégias possíveis, com prova necessária e risco de cada uma
4. Riscos (fato, análise e risco separados)
5. Melhor decisão e por que é a mais segura
```

Regras: não invente fatos, lei, súmula ou julgado; marque com `[VERIFICAR]` toda referência a conferir.

---
**Tags:** Avançado | Template | Jurídico & Advocacia | Penal
