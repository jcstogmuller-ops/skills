---
name: analise-completa-de-processos-juridicos-com-ia
description: Realizar análises profundas de processos com clareza, estratégia e indicação de próximos passos jurídicos viáveis.
---

# Análise Completa de Processos Jurídicos com IA

## Objetivo
Realizar análises profundas de processos com clareza, estratégia e indicação de próximos passos jurídicos viáveis.

## Quando usar
- Ao analisar processos complexos
- Para tomar decisões jurídicas mais estratégicas
- Para orientar clientes com clareza

## Como usar
1. Copie o prompt
2. Insira os dados do processo
3. Receba análise estruturada
4. Ajuste e utilize

## Processo criminal

Em inquérito, ação penal ou execução penal, não use o prompt genérico. Siga esta sequência de comandos da biblioteca criminal:

1. `penal:70-resumo-inquerito-processo-volumoso` (skill `analise-de-provas`) para ler os autos com página de cada informação;
2. `penal:53-linha-tempo-fatos-investigacao` e `penal:50-triagem-caso-criminal-novo` (skill `sistema-de-analise-estrategica-de-casos`);
3. `penal:54-mapa-teses-defensivas` para definir tese principal e subsidiárias;
4. a peça correspondente na skill `sistema-de-criacao-de-peticoes-e-recursos`.

## O Prompt
```
Você é um advogado especialista em análise estratégica de processos.

Processo: [descreva]

Entregue:
1. Análise completa
2. Riscos
3. Oportunidades
4. Próximos passos jurídicos
```

## Exemplo de uso

### Input


### Output


---
**Tags:** Avançado | Template | Jurídico & Advocacia
