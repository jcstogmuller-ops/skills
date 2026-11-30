---
name: sistema-de-criacao-de-peticoes-e-recursos
description: "Elabora petições e recursos com estrutura, argumentos e texto base. Inclui o módulo penal com 49 comandos revisados (peças processuais penais e execução penal): acesso aos autos, diligências no inquérito, ANPP, custódia, relaxamento, liberdade provisória, revogação de preventiva, domiciliar, cautelares, medidas protetivas, habeas corpus, restituição de bens, resposta à acusação, defesa prévia na Lei de Drogas, prova ilícita, memoriais, apelação, RESE, embargos, REsp e RE, agravo, revisão criminal, júri, progressão, livramento, remição, indulto, falta grave, agravo em execução e reabilitação. Ative em pedidos como 'faça a petição', 'redija o recurso', 'habeas corpus', 'resposta à acusação', 'apelação criminal', 'pedido de progressão' ou quando o usuário chamar um comando 'penal:NN-...'."
---

# Sistema de Criação de Petições e Recursos

## Objetivo

Ganhar velocidade na elaboração de documentos jurídicos sem perder segurança técnica.

## Roteamento

1. **Matéria penal ou execução penal**: use o módulo penal abaixo. Ele prevalece sobre o prompt genérico.
2. **Demais matérias**: use o prompt genérico do fim deste arquivo, aplicando a skill `firac` em toda peça com tese.

## Módulo penal

Os comandos estão em dois arquivos de referência. Leia apenas o arquivo do comando pedido e, dentro dele, as regras comuns (R1 a R9) e o comando específico.

| Arquivo | Comandos | Conteúdo |
|---|---|---|
| `references/penal-pecas-processuais.md` | `penal:01` a `penal:38` | Investigação, prisão e liberdade, cautelares, habeas corpus, defesa escrita, nulidades, recursos, ações autônomas e júri |
| `references/penal-execucao.md` | `penal:39` a `penal:49` | Guia de execução, cálculo, progressão, livramento, remição, indulto, falta grave, agravo, saúde, multa e reabilitação |
| `references/penal-fontes-de-partida.md` | todos | Súmulas, precedentes e marcos legislativos que os comandos podem citar, sempre com `[VERIFICAR]` |

Como escolher o comando:

- Pedido nomeado (`penal:15-...`): abra o comando indicado.
- Pedido descritivo ("preciso de um HC", "o juiz negou a progressão"): localize no índice do arquivo o comando de finalidade mais próxima. Se dois couberem, diga qual escolheu e por quê.
- Cliente preso ou prazo em até 48 horas: priorize os comandos marcados como urgentes e aplique o modo rápido (R2).
- Antes de redigir peça de defesa, quando a denúncia ou a decisão ainda não foi mapeada, rode primeiro `penal:21-mapa-ataque-denuncia` ou `penal:27-triagem-recursal-penal`.
- Depois de redigir, rode `penal:78-auditor-citacoes-revisor-final` (skill `analise-de-provas`) como última etapa antes do protocolo.

Toda peça penal segue o protocolo R7: bloco FIRAC de primeira página, critério provável do julgador, corpo pelo FIRAC, pedidos principal e subsidiários e checklist final.

## Prompt genérico (demais matérias)

```
Você é um advogado sênior especialista na matéria do caso.

Caso: [descreva, com a linha do tempo processual]

Entregue:
1. Bloco FIRAC de primeira página (skill firac)
2. Critério provável do julgador e por que a solução pedida é a mais segura
3. Estrutura da peça
4. Argumentos, cada um ligado a fato e prova
5. Texto base com pedidos principal e subsidiários
6. Checklist final antes do protocolo
```

Regras: não invente fatos, lei, súmula ou julgado; marque com `[VERIFICAR]` toda referência a conferir; sem jargão nem travessões.

---
**Tags:** Avançado | Template | Jurídico & Advocacia | Penal
