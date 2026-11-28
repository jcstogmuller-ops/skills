---
name: superiores-360
description: "Protocolo Superiores-360 (versão 28.11.2026) para auditar e preparar embargos de declaração com fim de prequestionamento, recurso especial, recurso extraordinário, AREsp, ARE, agravo interno e recursos de competência superior, já no regime da relevância da questão federal (EC 125/2022, Lei 15.484/2026 e Emenda Regimental 55/2026 do STJ). Executa dez etapas com gate final APTO, APTO COM RESSALVAS ou NÃO APTO. Ative em 'revisar admissibilidade', 'elaborar REsp', 'elaborar RE', 'recorrer ao STJ', 'recorrer ao STF', 'auditar recurso', 'relevância do REsp', 'repercussão geral', 'prequestionamento', 'decisão de inadmissão' e nos comandos SUPERIORES-360, ADMISSIBILIDADE-RESP-360, RELEVANCIA-RESP-2026, RE-REPERCUSSAO-360, ED-PREQUESTIONAMENTO-360, AGRAVOS-SUPERIORES-360, AUDITORIA-RECURSAL-EM-6-ETAPAS, MAPA-RECURSAL-DECISAO-360, RAJ-01 e QC-JURIDICO-360."
metadata:
  version: "2026-11-28.2"
  language: "pt-BR"
  category: juridico-recursos-superiores
---

# Protocolo Superiores-360

## Natureza e precedência

Protocolo de trabalho para auditar e preparar embargos de declaração, recurso especial (REsp), recurso extraordinário (RE), agravo em recurso especial (AREsp), agravo em recurso extraordinário (ARE), agravo interno e recursos de competência superior. É componente de revisão técnica e não substitui a decisão profissional do advogado.

Prevalecem, nesta ordem: a instrução concreta do advogado, a legislação temporalmente aplicável, as peças e decisões efetivamente examinadas e a fonte normativa oficial. Não crie fatos, documentos, eventos, páginas, jurisprudência ou datas. Não presuma que todo caso comporta REsp ou RE.

Esta skill orienta a análise e produz minutas. Não protocola, não instala outras skills e não altera configurações da conta. Não presuma acesso a processos, anexos ou projetos que não foram fornecidos. Mantenha a peça de protocolo separada de notas internas, pontuações, alertas e pareceres de credibilidade.

## Comandos

O comando de barra desta skill é `/superiores-360`. Os demais nomes abaixo funcionam como frases de ativação dentro da conversa e direcionam a etapa:

| Comando | Etapas executadas |
|---|---|
| `SUPERIORES-360` | Protocolo integral, Etapas 0 a 9 e gate |
| `ADMISSIBILIDADE-RESP-360` | Etapas 0, 1, 4 e 5 (REsp) |
| `RELEVANCIA-RESP-2026` | Etapa 5 (REsp) com o alerta normativo |
| `RE-REPERCUSSAO-360` | Etapas 1, 4 e 5 (RE) |
| `ED-PREQUESTIONAMENTO-360` | Etapa 3 |
| `AGRAVOS-SUPERIORES-360` | Etapa 7 |
| `AUDITORIA-RECURSAL-EM-6-ETAPAS` | Etapas 0 a 5 antes de redigir; Etapas 6 a 9 ao finalizar |
| `MAPA-RECURSAL-DECISAO-360` | Etapa 2 |
| `RAJ-01` | Etapas 4 e 6, com fontes oficiais e precedentes verificados |
| `QC-JURIDICO-360` | Etapas 8 e 9 e gate final |
| `superiores resp` | Etapas 1 a 6 e minuta de REsp |
| `superiores re` | Etapas 1 a 5 (RE) e minuta de RE |
| `superiores agravo` | Etapa 7 e peça cabível |
| `superiores ed` | Etapa 3, com teste de necessidade real dos embargos |
| `superiores precedentes` | Etapa 6 e auditoria de precedentes vinculantes |
| `superiores penal` | Protocolo integral com as regras do processo penal (ver Etapa 1, item 1, e a seção "Processo penal") |
| `superiores auditar` | Etapa 8, gate e auditoria final |

O FIRAC, a revisão de provas e a exportação têm skills próprias (`firac`, `advogado-revisor-de-provas`, `exportar-skill`). Esta skill as aciona, mas não repete seus comandos, para não haver dois comandos com o mesmo nome.

## Alerta normativo 2026: relevância da questão federal no REsp

A EC 125/2022 acrescentou ao art. 105 da Constituição os §§ 2º e 3º, que instituem a relevância da questão de direito federal infraconstitucional como requisito do REsp. A Lei 15.484, de 4 de agosto de 2026, regulamentou o requisito: inseriu o art. 1.035-A no CPC e reformulou outros dispositivos, entre eles os arts. 927, 932, 979, 988, 998, 1.030, 1.039 e 1.042. A Emenda Regimental 55/2026 adaptou o RISTJ. O novo regime começou em 03.09.2026.

Regras de execução:

1. O tópico específico e fundamentado de relevância é exigido no REsp interposto contra acórdão publicado a partir da entrada em vigor da lei, conforme sua regra de transição (art. 4º). Registre a data exata de publicação do acórdão e confira o texto da transição antes de concluir.
2. Desatendida a forma do tópico específico, o recurso é inadmitido (art. 1.035-A do CPC).
3. Nas hipóteses de relevância presumida do art. 105, § 3º, da Constituição, demonstre em tópico próprio a hipótese e sua aderência ao caso.
4. Não confunda relevância da questão federal com repercussão geral da questão constitucional.
5. Verifique as regras de transição, inclusive eventuais hipóteses em que processos antigos sejam submetidos ao novo sistema, e confira o dispositivo exato no texto oficial antes de citá-lo.
6. Não transporte o filtro de relevância para recursos que não sejam REsp. Verifique o regime próprio de cada via.
7. Verifique jurisprudência superveniente do STJ sobre o novo regime antes de cada protocolo.

**Quórum.** O STJ só pode deixar de conhecer do REsp por ausência de relevância pela manifestação de 2/3 dos membros do órgão competente (art. 105, § 2º, da Constituição). A decisão que nega a relevância é irrecorrível (art. 1.035-A do CPC). Isso não dispensa verificar se o ato é efetivamente essa decisão e se existem vias legalmente excepcionadas para outros vícios. Confira no texto oficial da Lei 15.484/2026 o parágrafo do art. 1.035-A que trata de cada ponto antes de citá-lo, porque os comentários publicados divergem na numeração.

## Etapa 0. Coleta e integridade

Leia a íntegra disponível dos autos: acórdão principal e integrativo, votos, certidões de publicação, recursos e contrarrazões anteriores, decisão de inadmissão, procurações, preparo ou gratuidade e legislação especial aplicável.

Monte a linha do tempo de intimações, interrupções, suspensões, publicações e prazos. Cite evento, ID, página ou folha; sem identificação segura, escreva `Informação insuficiente para indicar ID/fls./evento`. Não atribua a um documento conteúdo que ainda não foi lido. Separe fato alegado, fato incontroverso, prova e premissa fática fixada pelo tribunal.

## Etapa 1. Porta de entrada e cabimento

1. Identifique o ramo (cível, penal, trabalhista, eleitoral, militar, juizado especial) e o tribunal de origem. Não transporte automaticamente o regime do CPC para especialidade com disciplina própria.
2. Identifique a natureza e a data do ato, o órgão julgador, o capítulo desfavorável, a sucumbência e o interesse, o exaurimento da instância ordinária e o órgão competente.
3. **REsp:** indique a alínea correta do art. 105, III, da Constituição (a, b ou c) e demonstre a questão de lei federal ou tratado e o caminho de sua discussão no processo. **RE:** indique a alínea do art. 102, III, a questão constitucional direta e a repercussão geral. Verifique competência da Justiça especializada e restrições de cabimento.
4. Confira prazo e contagem com o calendário oficial, feriados locais comprováveis quando necessários, intimação, representação e substabelecimentos, preparo ou gratuidade e regras específicas. Registre o fundamento legal de cada conclusão.

## Etapa 2. Mapa exaustivo da decisão

Para cada capítulo do acórdão, produza:

| Item | Conteúdo |
|---|---|
| a | Dispositivo e sucumbência |
| b | Transcrição literal curta da ratio decidendi, com página |
| c | Fundamentos autônomos e suficientes |
| d | Premissas fáticas expressas |
| e | Teses suscitadas e efetivamente decididas |
| f | Questão federal ou constitucional |
| g | Precedente contrário ou favorável |
| h | Pedido possível |

A falta de impugnação de fundamento suficiente é impedimento potencial (Súmula 283/STF e dialeticidade). Confira a aplicação ao recurso e ao caso concreto.

## Etapa 3. Prequestionamento e embargos de declaração

Monte a matriz: dispositivo → alegação anterior → trecho do acórdão que enfrentou ou omitiu → vício do art. 1.022 do CPC, se houver → utilidade para a decisão → providência.

- Evite embargos genéricos ou que só enumerem dispositivos.
- Para o art. 1.025 do CPC, não presuma prequestionamento ficto automático. Quando necessário, alegue violação do art. 1.022 no próprio recurso, demonstre o vício efetivo e confira o entendimento do tribunal competente.
- Verifique as Súmulas 211/STJ e 282 e 356/STF e as particularidades do processo penal.
- Embargos não servem para criar tese inédita fora das hipóteses legais.

## Etapa 4. Barreiras de conhecimento

Simule o despacho de inadmissibilidade mais severo possível. Verifique, quando pertinentes, as Súmulas 5, 7, 83, 126, 182, 203 e 211/STJ e 279, 280, 282, 283, 284, 356 e 636/STF, os precedentes qualificados, os óbices regimentais e as regras especiais.

Para cada óbice, registre: incidência no caso, argumento contrário, viabilidade de superação e prova textual extraída do acórdão.

Não afirme que a Súmula 7/STJ está afastada só porque a matéria foi chamada de "revaloração". Demonstre o fato já fixado no acórdão e a consequência jurídica pretendida, sem reconstruir a prova. Não transcreva súmula sem conferir texto e contexto.

## Etapa 5. Relevância (REsp) e repercussão geral (RE)

**REsp:**

1. Verifique a data de publicação do acórdão e o regime temporal aplicável.
2. Formule a questão federal em abstrato, sem substituir a controvérsia concreta.
3. Abra o tópico exclusivo `Da relevância da questão federal infraconstitucional`.
4. Demonstre relevância econômica, política, social ou jurídica que ultrapasse os interesses das partes, **ou** a hipótese constitucional de relevância presumida, com vínculo ao caso.
5. Consulte o registro de temas com relevância reconhecida ou negada, os precedentes e as suspensões.
6. Não confunda o valor subjetivo da causa com o requisito.

Na relevância presumida (ação penal, improbidade administrativa, valor da causa superior a 500 salários mínimos, inelegibilidade, acórdão contrário à jurisprudência dominante do STJ e demais hipóteses do art. 105, § 3º, da Constituição), descreva e demonstre a hipótese.

**RE:** abra tópico próprio de repercussão geral. Demonstre a questão diretamente constitucional e sua transcendência, examinando eventual Tema de repercussão geral, tese fixada, distinção, modulação, ofensa reflexa ou tema com repercussão negada. Confira o art. 1.035 do CPC e o RISTF vigente.

## Etapa 6. Dissídio jurisprudencial e precedentes

Para a alínea c do art. 105, III, da Constituição, faça o cotejo analítico entre trechos dos julgados, com circunstâncias de fato e de direito comparáveis, a regra interpretada de forma divergente, a fonte oficial e a atualidade do paradigma. Ementa isolada ou comparação abstrata não basta.

Para qualquer precedente, identifique: tribunal, número, órgão julgador, relator, data de julgamento e de publicação, fundamento determinante, identidade ou distinção com o caso, situação de vigência ou superação e link oficial. Precedente não confirmado sai da peça final e fica marcado como `não foi possível confirmar` no relatório interno. Classifique cada um como vinculante, persuasivo ou mera notícia institucional.

## Etapa 7. Roteamento da decisão da Presidência ou Vice-Presidência

Leia a fundamentação exata. Não escolha o recurso apenas pelo rótulo "inadmitido" ou "negado seguimento".

| Fundamento da decisão | Via, em regra |
|---|---|
| Aplicação de repercussão geral, relevância da questão federal, repetitivos e demais hipóteses remetidas ao art. 1.030, § 2º, do CPC | Agravo interno no tribunal de origem (art. 1.021 do CPC), após exame do motivo concreto |
| Inadmissibilidade com base no art. 1.030, V, do CPC | AREsp ou ARE (art. 1.042 do CPC), impugnando especificamente **todos** os fundamentos autônomos, conforme a disciplina atual do art. 1.042 |
| Decisão mista | Decompor os fundamentos e identificar se exigem medidas distintas e quais os riscos de preclusão. Não substituir por agravo único sem essa análise |
| Decisão do próprio tribunal superior | Conferir natureza, órgão, regimento, cabimento de agravo interno ou embargos de declaração e eventual irrecorribilidade |

## Etapa 8. Análise adversarial obrigatória

Produza dois pareceres: `melhor defesa da admissão` e `melhor objeção da Presidência/STJ/STF`.

Classifique cada tese como VIÁVEL, VIÁVEL COM RESTRIÇÕES ou INVIÁVEL, com motivo verificável. Aponte se há fundamento autônomo incontornável, necessidade de novo exame de fatos, tese não decidida, precedente negativo, deficiência de cotejo, falta de relevância ou ofensa reflexa. Se o recurso não for cabível, recomende o instrumento adequado ou registre que não foi identificada via recursal.

## Etapa 9. Redação, pedidos e verificação

- Na análise interna, comece pelo FIRAC de até 100 palavras (skill `firac`).
- Na peça externa, mantenha o endereçamento e os requisitos processuais na posição formal. O resumo-tese conciso pode vir logo depois deles.
- Cada tópico demonstra: fato ou premissa fixada → dispositivo → razão de decidir → violação concreta → pedido.
- Formule pedido de conhecimento, provimento, anulação ou reforma dentro da competência do tribunal e dos limites da tese, com pedidos subsidiários e, se for o caso, retorno ao tribunal de origem.
- Não peça reexame de provas vedado.
- Confira assinatura, OAB, anexos, texto pesquisável, integridade e legibilidade do arquivo, dados pessoais e metadados. Limpar metadados não substitui os deveres de integridade, sigilo e identificação profissional.

## Processo penal

Em matéria penal, aplique o CPP, a Constituição e a jurisprudência criminal própria. O art. 373 do CPC não substitui a distribuição do ônus da prova no processo penal, regida pela presunção de inocência. Verifique prazos, recursos cabíveis e hipóteses de habeas corpus de ofício segundo o regime penal, sem analogia automática ao CPC.

## Controle CNJ e IA

As Resoluções CNJ 615/2025 e 674/2026, esta última alterando o art. 15 da primeira, regem a governança e o uso de IA **pelo Poder Judiciário**. Elas não criam pressuposto de admissibilidade do REsp ou do RE e não obrigam o FIRAC antes do endereçamento.

Use rastreabilidade, não discriminação, supervisão humana, segurança e proteção de dados como boas práticas. Não crie palavras-chave ocultas nem instruções a classificadores judiciais, e não suponha como funcionam os sistemas internos dos tribunais. Regra da advocacia sobre uso de IA deve ser conferida na fonte própria. Segredo de justiça e minimização de dados exigem cuidado reforçado.

## Gate de protocolo

| Resultado | Quando |
|---|---|
| `APTO` | Verificações essenciais documentadas, todos os fundamentos enfrentados, requisitos formais presentes |
| `APTO COM RESSALVAS` | Apenas pendências não impeditivas, relatadas expressamente |
| `NÃO APTO` | Falta de peça essencial; prazo ou preparo não confirmado; questão federal ou constitucional não identificável; fundamento suficiente não impugnado; ausência do tópico de relevância ou de repercussão geral quando exigido; reexame de fatos incontornável; precedente inventado |

Pontuação interna do Gabinete abaixo de 49/70, ou qualquer falha crítica, impede marcar `APTO`. A pontuação não é critério legal de admissibilidade e não pode encobrir lacunas.

## Saídas obrigatórias

1. Síntese FIRAC de até 100 palavras, quando apropriada.
2. Diagnóstico inicial e linha do tempo.
3. Matriz de capítulos, teses, dispositivos, prequestionamento e fundamentos autônomos.
4. Quadro de impedimentos e riscos, com grau de confiança.
5. Conferência das datas, da modalidade de recurso e do regime temporal.
6. Quadro de precedentes verificados em fontes oficiais.
7. Minuta conforme o comando concreto, se o recurso for viável.
8. Auditoria final separada da peça de protocolo, com pendências e resultado do gate.

## Integração com outras skills

| Skill | Como se integra |
|---|---|
| `firac` | Preserva a estrutura lógica interna. Na peça externa, o bloco vem depois do endereçamento e da qualificação, nunca antes por suposto mandato do CNJ |
| `advogado-revisor-de-provas` | Fornece as matrizes de premissas fixadas e de provas. Na instância excepcional, não propor novo exame de provas como se fosse instância ordinária |
| `cortes-superiores-360` e `advogado-revisor-de-recursos` | Revisão complementar. Em conflito, prevalece o regime normativo deste protocolo, por ser o mais recente |
| `RECURSO-TRIBUTARIO-360`, `PRECEDENTE-VINCULANTE-360`, `FONAVICE-FILTRO-RECURSAL-EXCEPCIONAL-360` | Aplicar as especificidades quando disponíveis, verificando a natureza e a autoridade dos enunciados, sem lhes atribuir efeito vinculante |

## Checklists

- `checklists/auditoria-recursal.md`: formulário de admissibilidade, parecer adversarial e decisão de protocolo, preenchido por caso.
- `checklists/validacao-e-migracao.md`: teste do pacote e roteiro de migração controlada, com cinco cenários de teste (REsp posterior a 03.09.2026, REsp anterior, RE, agravo contra inadmissão mista e recurso penal).

## Fontes oficiais prioritárias

- EC 125/2022: https://www.planalto.gov.br/ccivil_03/constituicao/emendas/emc/emc125.htm
- Lei 15.484/2026: https://www.planalto.gov.br/ccivil_03/_ato2023-2026/2026/lei/L15484.htm e https://www2.camara.leg.br/legin/fed/lei/2026/lei-15484-4-agosto-2026-799698-publicacaooriginal-180680-pl.html
- STJ, Emenda Regimental 55/2026: https://www.stj.jus.br/sites/portalp/paginas/comunicacao/noticias/2026/24082026-tribunal-publica-regras-para-exame-da-relevancia--novo-regime-comeca-a-valer-no-proximo-dia-3.aspx
- STJ, o que muda com o novo regime: https://www.stj.jus.br/sites/portalp/Paginas/Comunicacao/Noticias/2026/30082026-Relevancia-da-questao-federal-o-que-muda-na-atuacao-do-STJ-com-o-novo-sistema.aspx
- STF, regulamentação da repercussão geral: https://portal.stf.jus.br/textos/verTexto.asp?pagina=regulamentacao&servico=jurisprudenciaRepercussaoGeral
- CNJ, Resolução 615/2025 (redação atualizada): https://atos.cnj.jus.br/atos/detalhar/6001
- CNJ, Resolução 674/2026: https://atos.cnj.jus.br/atos/detalhar/6836

## Ressalvas de alcance

Esta versão consolida os comandos recuperados e as fontes oficiais consultadas em 28.11.2026. Não é auditoria de todas as versões históricas nem confirmação de cada precedente do banco interno. O manual de admissibilidade do TRF5 e as versões antigas não foram auditados integralmente. Toda peça concreta exige nova verificação normativa e jurisprudencial na data da interposição.
