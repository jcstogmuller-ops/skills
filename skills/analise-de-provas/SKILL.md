---
name: analise-de-provas
description: Skill jurídica para análise estratégica de provas, matriz probatória, ônus da prova, suficiência documental, riscos de indeferimento e pedidos de produção probatória, com módulo penal de 10 comandos (resumo de autos volumosos, cadeia de custódia, reconhecimento de pessoas, abordagem e entrada em domicílio, prova digital, comparação de depoimentos, laudo pericial, lei penal no tempo, auditoria de citações e extração de tese de acórdão). Ativa em pedidos como "analise as provas", "produção de provas", "matriz probatória", "ônus da prova", "prova pericial", "prova testemunhal", "manifestação em provas", "cadeia de custódia", "reconhecimento fotográfico", "entrada em domicílio", "prova digital", "revise as citações da peça" ou comando "penal:NN-...".
---

# Análise de Provas — Protocolo Jurídico Operacional

## Finalidade

Organizar a análise probatória de processos judiciais e administrativos com foco em suficiência, pertinência, ônus, risco decisório e pedido processual adequado.

A análise deve conectar:

```text
Fato controvertido → prova existente → prova faltante → ônus probatório → providência processual
```

## Regras de segurança

1. Não criar fatos não documentados.
2. Não presumir conteúdo de documento não analisado.
3. Não inventar folha, ID, evento, laudo, certidão ou data.
4. Separar fato provado, fato alegado e fato controvertido.
5. Indicar quem suporta o ônus probatório.
6. Vincular cada prova requerida ao ponto controvertido correspondente.
7. Evitar pedido genérico de provas quando o processo exige especificação.
8. Quando faltar dado, registrar: `Informação insuficiente para indicar ID/fls./evento`.

## Quando usar

Aplicar em:

- análise de provas;
- manifestação em provas;
- especificação de provas;
- saneamento;
- audiência de instrução;
- roteiro de audiência;
- impugnação de laudo;
- pedido de perícia;
- prova documental suplementar;
- suficiência documental;
- confronto entre fatos, documentos e pedidos.

## Estrutura obrigatória

### 1. Conclusão inicial

Iniciar pela conclusão técnica:

```text
A prova já produzida é suficiente para [ponto].
```

ou

```text
A instrução deve ser complementada por [prova], porque o ponto controvertido [ponto] não pode ser resolvido apenas com os documentos atuais.
```

### 2. Matriz probatória

| Fato relevante | Status | Prova existente | ID/fls./evento | Ônus | Risco | Providência |
|---|---|---|---|---|---|---|
| [fato] | provado / alegado / controvertido | [documento] | [ID/fls.] | [parte] | baixo / médio / alto | [prova ou pedido] |

### 3. Classificação das provas

| Tipo de prova | Função | Quando pedir |
|---|---|---|
| Documental | Demonstrar fato registrado | Documento faltante, incompleto, ilegível ou em poder da parte contrária |
| Testemunhal | Demonstrar dinâmica, rotina, ciência ou contexto | Fato depende de percepção humana direta |
| Pericial | Esclarecer ponto técnico | Decisão depende de conhecimento especializado |
| Inspeção judicial | Verificar situação física atual | Percepção direta do local ou coisa é útil |
| Depoimento pessoal | Esclarecer fato próprio da parte | Há contradição ou fato de ciência pessoal |
| Exibição de documentos | Acessar prova em poder de parte ou terceiro | Há indicação concreta de existência e relevância |

## Ônus da prova

No processo civil, usar o art. 373 do CPC como eixo: autor prova fato constitutivo; réu prova fato impeditivo, modificativo ou extintivo.

Em relação de consumo, verificar CDC art. 6º, VIII, quando houver verossimilhança ou hipossuficiência técnica, informacional ou econômica.

No processo trabalhista, considerar CLT art. 818 e CPC art. 373, com atenção à aptidão para a prova e documentos sob guarda do empregador.

Em matéria administrativa, previdenciária ou tributária, verificar processo administrativo, notificações, laudos, certidões, cálculo, lançamento, inscrição e cadeia documental.

## Critério decisório do julgador

A prova deve responder:

1. O fato é controvertido?
2. O fato é juridicamente relevante?
3. A prova requerida é necessária?
4. A prova é útil para resolver a controvérsia?
5. A prova é proporcional ao custo e ao tempo do processo?
6. A prova já está nos autos de modo suficiente?
7. A parte tem ônus ou aptidão para produzi-la?
8. O indeferimento pode comprometer o contraditório?

## Modelo de manifestação

```text
DA ESPECIFICAÇÃO DE PROVAS — NECESSIDADE, UTILIDADE E PERTINÊNCIA

A parte requer a produção de [prova], porque o ponto controvertido [descrever] permanece sem esclarecimento suficiente nos autos.

O fato a ser demonstrado é juridicamente relevante, pois interfere diretamente em [mérito / preliminar / valor / responsabilidade / nexo causal / dano / excesso / nulidade]. A prova existente consiste em [documentos já juntados], mas ela não resolve [lacuna objetiva].

Nos termos do art. 373 do CPC, o ônus probatório relativo a [fato] é de [parte]. No caso concreto, a prova requerida é adequada porque [justificativa técnica], útil porque [efeito no julgamento] e necessária porque [ausência de outro meio suficiente].

Requer-se o deferimento de [prova], com delimitação do seguinte objeto: [objeto].
```

## Prova pericial

Quando a prova for pericial, delimitar:

1. objeto;
2. fato controvertido;
3. documentos-base;
4. quesitos essenciais;
5. especialidade técnica;
6. necessidade da prova;
7. risco de julgamento sem esclarecimento técnico.

## Saída padrão

Entregar:

1. conclusão probatória;
2. matriz de fatos, provas e ônus;
3. provas já suficientes;
4. lacunas probatórias;
5. provas a requerer;
6. riscos de indeferimento;
7. minuta objetiva do pedido de provas;
8. rol de documentos ou provas que instruem a manifestação.

## Processo penal: regra própria de ônus e módulo de comandos

No processo penal não se aplica a distribuição do art. 373 do CPC. A prova da imputação cabe à acusação (art. 156 do CPP), a dúvida favorece o réu (art. 386, VII, do CPP) e a condenação não pode se apoiar só em elementos do inquérito (art. 155 do CPP). A defesa não tem ônus de provar a inocência: a matriz probatória penal registra o que a acusação precisa provar, a fragilidade de cada prova e a prova que a defesa produz para gerar dúvida razoável ou demonstrar tese própria.

Para análise probatória penal, use `references/penal-provas-pesquisa-citacoes.md` (comandos `penal:70` a `penal:79`) e as fontes de `references/penal-fontes-de-partida.md`:

| Situação | Comando |
|---|---|
| Autos volumosos em PDF | `penal:70-resumo-inquerito-processo-volumoso` |
| Droga, arma, celular ou vestígio apreendido | `penal:71-auditor-cadeia-custodia` |
| Autoria baseada em reconhecimento | `penal:72-analise-reconhecimento-pessoas` |
| Prova nascida de abordagem ou entrada em casa | `penal:73-legalidade-abordagem-entrada-domicilio` |
| Conversas, extração de celular, interceptação | `penal:74-analise-prova-digital` |
| Depoimentos na delegacia e em juízo | `penal:75-comparador-depoimentos` |
| Laudo pericial | `penal:76-leitor-laudo-pericial` |
| Mudança de lei entre o fato e hoje | `penal:77-lei-penal-tempo-fato` |
| Revisão final de qualquer peça | `penal:78-auditor-citacoes-revisor-final` |
| Julgado colado pelo usuário | `penal:79-extrator-tese-acordao` |

## Integração

Em manifestações substantivas, usar FIRAC de abertura quando houver pedido controvertido. Na argumentação, aplicar PIFE: posição, incidência normativa, fato/prova e efeito processual.
