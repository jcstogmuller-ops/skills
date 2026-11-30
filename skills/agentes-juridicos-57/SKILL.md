---
name: agentes-juridicos-57
description: Pacote de 57 agentes jurídicos para rotinas de escritório, contencioso, pesquisa, contratos, família, trabalhista, previdenciário, tributário, empresarial, consumidor, execução e criminal (89 comandos penal:NN). Ativa em pedidos como "use os 57 agentes", "instale os agentes", "roteie para agente", "qual agente usar", "orquestre agentes jurídicos" e "biblioteca de agentes jurídicos".
---

# Agentes Jurídicos 57 — Biblioteca Operacional

## Finalidade

Esta skill registra e orquestra os 57 agentes jurídicos do pacote `57 Agents advocacia`, permitindo selecionar o agente adequado conforme a tarefa processual ou administrativa.

A lógica de uso é:

```text
Pedido do usuário → área jurídica → fase processual → agente adequado → produto final
```

## Regras gerais

1. Selecionar o agente mais específico disponível.
2. Não usar agente genérico quando houver agente especializado.
3. Aplicar FIRAC quando houver peça substantiva, recurso, parecer ou manifestação com tese.
4. Aplicar análise de provas quando a tarefa envolver documentos, fatos controvertidos, laudo, audiência ou instrução.
5. Não inventar fatos, documentos, jurisprudência, folhas, IDs ou eventos.
6. Quando faltar informação, sinalizar a lacuna e prosseguir com a melhor estrutura possível.
7. Em tarefas complexas, usar Graphity para ordenar dependências entre agentes.

## Lista dos 57 agentes

| Nº | Agente | Função principal |
|---:|---|---|
| 01 | monitor-dje-djen | Monitoramento de publicações judiciais e diários oficiais |
| 02 | lembrete-prazo | Controle e lembrete de prazos processuais |
| 03 | andamento-processual | Leitura e síntese de andamento processual |
| 04 | intimacao | Análise de intimações e providências cabíveis |
| 05 | ciencia | Petições simples de ciência e registro processual |
| 06 | peticao-inicial-civel | Estruturação de petição inicial cível |
| 07 | contestacao-civel | Defesa cível e contestação ponto a ponto |
| 08 | recurso | Estrutura recursal geral |
| 09 | parecer-juridico | Parecer técnico com riscos, fundamentos e conclusão |
| 10 | procuracao | Procurações, substabelecimentos e poderes |
| 11 | jurisprudencia-stj-stf | Pesquisa e organização de precedentes STF/STJ |
| 12 | doutrina | Organização de fundamento doutrinário |
| 13 | lei-e-sumula | Pesquisa normativa e súmulas aplicáveis |
| 14 | tese-repetitiva | Teses repetitivas e precedentes qualificados |
| 15 | ementario | Organização de ementas e precedentes |
| 16 | triagem-novo-caso | Triagem inicial de novo atendimento ou demanda |
| 17 | orientacao-inicial | Orientação jurídica inicial ao cliente |
| 18 | onboarding-cliente | Entrada de cliente, documentos e briefing |
| 19 | follow-up-cliente | Acompanhamento e comunicação com cliente |
| 20 | revisao-clausula | Revisão de cláusulas contratuais |
| 21 | comparacao-contratos | Comparação entre versões contratuais |
| 22 | direito-digital-lgpd | LGPD, privacidade e direito digital |
| 23 | due-diligence | Due diligence jurídica e documental |
| 24 | cobranca-honorarios | Cobrança de honorários e gestão de recebíveis |
| 25 | agenda-audiencia | Organização de audiência e pauta |
| 26 | resumo-processo | Síntese de autos e linha do tempo processual |
| 27 | backup-escritorio | Rotina de backup e organização documental |
| 28 | apelacao-civel | Apelação cível e estrutura recursal específica |
| 29 | agravo-instrumento | Agravo de instrumento, peças e efeito suspensivo |
| 30 | acao-cobranca | Ação de cobrança e prova da dívida |
| 31 | reclamacao-trabalhista-inicial | Inicial trabalhista |
| 32 | defesa-trabalhista-empregador | Contestação trabalhista pelo empregador |
| 33 | calculo-verbas-rescisorias | Cálculo e conferência de verbas rescisórias |
| 34 | divorcio-consensual | Divórcio consensual e acordo |
| 35 | divorcio-litigioso | Divórcio litigioso e estratégia contenciosa |
| 36 | acao-alimentos | Alimentos, revisão, exoneração e execução |
| 37 | inventario-extrajudicial | Inventário extrajudicial e documentação |
| 38 | guarda-compartilhada | Guarda, convivência e melhor interesse |
| 39 | defesa-criminal-resposta-acusacao | Resposta à acusação e teses defensivas; versão completa em `penal:19` e `penal:21` |
| 40 | habeas-corpus | Habeas corpus e constrangimento ilegal; versão completa em `penal:15` e `penal:16` |
| 41 | mandado-seguranca-tributario | Mandado de segurança tributário |
| 42 | embargos-execucao-fiscal | Embargos à execução fiscal |
| 43 | recuperacao-judicial-empresarial | Recuperação judicial empresarial |
| 44 | contrato-social-elaboracao | Elaboração de contrato social |
| 45 | acordo-acionistas | Acordo de acionistas e governança |
| 46 | acao-cdc-pratica-abusiva | Ação consumerista por prática abusiva |
| 47 | acao-despejo | Despejo, locação e retomada do imóvel |
| 48 | acao-renovatoria-locacao | Ação renovatória de locação empresarial |
| 49 | usucapiao-extrajudicial | Usucapião extrajudicial |
| 50 | usucapiao-judicial | Usucapião judicial |
| 51 | aposentadoria-tempo-contribuicao | Aposentadoria por tempo de contribuição |
| 52 | bpc-loas | BPC/LOAS e vulnerabilidade social |
| 53 | auxilio-doenca-recurso | Recurso em auxílio-doença/incapacidade |
| 54 | cumprimento-sentenca | Cumprimento de sentença |
| 55 | impugnacao-cumprimento-sentenca | Impugnação ao cumprimento de sentença |
| 56 | calculo-judicial-atualizacao | Atualização de cálculos judiciais |
| 57 | minuta-contrato-servicos | Minuta de contrato de prestação de serviços |

## Roteamento por tarefa

| Tarefa | Agente principal | Agentes auxiliares |
|---|---|---|
| Analisar processo completo | 26-resumo-processo | 03-andamento-processual, analise-de-provas, firac |
| Responder intimação | 04-intimacao | 03-andamento-processual, 05-ciencia, sistema-de-criacao-de-peticoes-e-recursos |
| Criar inicial cível | 06-peticao-inicial-civel | 11-jurisprudencia-stj-stf, 13-lei-e-sumula, pecas-persuasivas |
| Criar contestação | 07-contestacao-civel | analise-de-provas, firac |
| Interpor recurso | 08-recurso | 28-apelacao-civel, 29-agravo-instrumento, firac |
| Pesquisa de tese | 11-jurisprudencia-stj-stf | 12-doutrina, 13-lei-e-sumula, 14-tese-repetitiva |
| Audiência | 25-agenda-audiencia | analise-de-provas, 26-resumo-processo |
| Execução/cálculo | 54-cumprimento-sentenca | 55-impugnacao-cumprimento-sentenca, 56-calculo-judicial-atualizacao |
| Família | 34-divorcio-consensual | 35-divorcio-litigioso, 36-acao-alimentos, 38-guarda-compartilhada |
| Previdenciário | 51-aposentadoria-tempo-contribuicao | 52-bpc-loas, 53-auxilio-doenca-recurso |
| Tributário | 41-mandado-seguranca-tributario | 42-embargos-execucao-fiscal, 14-tese-repetitiva |
| Empresarial | 43-recuperacao-judicial-empresarial | 44-contrato-social-elaboracao, 45-acordo-acionistas, 23-due-diligence |
| Criminal (peça) | comando `penal:` da peça | 39-defesa-criminal-resposta-acusacao, 40-habeas-corpus, firac, `penal:78` |
| Criminal (estratégia) | `penal:50` triagem | `penal:53`, `penal:51`, `penal:61`, `penal:54`, `penal:55` |
| Criminal (execução) | `penal:39` mapa de benefícios | `penal:40` a `penal:49` |

## Módulo penal: 89 comandos da biblioteca criminal

Os agentes 39 e 40 são resumos. Para qualquer tarefa criminal, prefira o comando `penal:` específico, que traz perguntas iniciais, regras de segurança, protocolo FIRAC com critério provável do julgador e checklist. Cada arquivo de referência começa pelas regras comuns R1 a R9; as fontes citáveis estão em `references/penal-fontes-de-partida.md` de cada skill.

| Nº | Comando | Skill | Arquivo |
|---:|---|---|---|
| 1 | `penal:01-acesso-aos-autos-investigacao` | sistema-de-criacao-de-peticoes-e-recursos | references/penal-pecas-processuais.md |
| 2 | `penal:02-requerimento-diligencias-inquerito` | sistema-de-criacao-de-peticoes-e-recursos | references/penal-pecas-processuais.md |
| 3 | `penal:03-investigacao-defensiva` | sistema-de-criacao-de-peticoes-e-recursos | references/penal-pecas-processuais.md |
| 4 | `penal:04-memorial-defensivo-investigacao` | sistema-de-criacao-de-peticoes-e-recursos | references/penal-pecas-processuais.md |
| 5 | `penal:05-recusa-anpp-mp` | sistema-de-criacao-de-peticoes-e-recursos | references/penal-pecas-processuais.md |
| 6 | `penal:06-noticia-crime-representacao` | sistema-de-criacao-de-peticoes-e-recursos | references/penal-pecas-processuais.md |
| 7 | `penal:07-queixa-crime` | sistema-de-criacao-de-peticoes-e-recursos | references/penal-pecas-processuais.md |
| 8 | `penal:08-roteiro-audiencia-custodia` (urgente) | sistema-de-criacao-de-peticoes-e-recursos | references/penal-pecas-processuais.md |
| 9 | `penal:09-relaxamento-prisao-flagrante` (urgente) | sistema-de-criacao-de-peticoes-e-recursos | references/penal-pecas-processuais.md |
| 10 | `penal:10-liberdade-provisoria-fianca` (urgente) | sistema-de-criacao-de-peticoes-e-recursos | references/penal-pecas-processuais.md |
| 11 | `penal:11-revogacao-prisao-preventiva` (urgente) | sistema-de-criacao-de-peticoes-e-recursos | references/penal-pecas-processuais.md |
| 12 | `penal:12-prisao-domiciliar-substitutiva` (urgente) | sistema-de-criacao-de-peticoes-e-recursos | references/penal-pecas-processuais.md |
| 13 | `penal:13-revisao-flexibilizacao-cautelares-diversas` | sistema-de-criacao-de-peticoes-e-recursos | references/penal-pecas-processuais.md |
| 14 | `penal:14-manifestacao-sobre-medidas-protetivas` | sistema-de-criacao-de-peticoes-e-recursos | references/penal-pecas-processuais.md |
| 15 | `penal:15-habeas-corpus-liberatorio-preventivo` (urgente) | sistema-de-criacao-de-peticoes-e-recursos | references/penal-pecas-processuais.md |
| 16 | `penal:16-habeas-corpus-trancamento` | sistema-de-criacao-de-peticoes-e-recursos | references/penal-pecas-processuais.md |
| 17 | `penal:17-restituicao-coisa-apreendida` | sistema-de-criacao-de-peticoes-e-recursos | references/penal-pecas-processuais.md |
| 18 | `penal:18-recorrer-liberdade-prisao-sentenca` (urgente) | sistema-de-criacao-de-peticoes-e-recursos | references/penal-pecas-processuais.md |
| 19 | `penal:19-resposta-acusacao-completa` | sistema-de-criacao-de-peticoes-e-recursos | references/penal-pecas-processuais.md |
| 20 | `penal:20-defesa-previa-lei-drogas` | sistema-de-criacao-de-peticoes-e-recursos | references/penal-pecas-processuais.md |
| 21 | `penal:21-mapa-ataque-denuncia` | sistema-de-criacao-de-peticoes-e-recursos | references/penal-pecas-processuais.md |
| 22 | `penal:22-excecoes-incidentes-processuais` | sistema-de-criacao-de-peticoes-e-recursos | references/penal-pecas-processuais.md |
| 23 | `penal:23-desentranhamento-prova-ilicita` | sistema-de-criacao-de-peticoes-e-recursos | references/penal-pecas-processuais.md |
| 24 | `penal:24-alegacoes-finais-por-memoriais` | sistema-de-criacao-de-peticoes-e-recursos | references/penal-pecas-processuais.md |
| 25 | `penal:25-peticoes-rotina-criminal` | sistema-de-criacao-de-peticoes-e-recursos | references/penal-pecas-processuais.md |
| 26 | `penal:26-leitor-intimacao-prazo-penal` (urgente) | sistema-de-criacao-de-peticoes-e-recursos | references/penal-pecas-processuais.md |
| 27 | `penal:27-triagem-recursal-penal` | sistema-de-criacao-de-peticoes-e-recursos | references/penal-pecas-processuais.md |
| 28 | `penal:28-apelacao-criminal` | sistema-de-criacao-de-peticoes-e-recursos | references/penal-pecas-processuais.md |
| 29 | `penal:29-contrarrazoes-recurso-acusacao` | sistema-de-criacao-de-peticoes-e-recursos | references/penal-pecas-processuais.md |
| 30 | `penal:30-recurso-sentido-estrito` | sistema-de-criacao-de-peticoes-e-recursos | references/penal-pecas-processuais.md |
| 31 | `penal:31-embargos-declaracao-penais` | sistema-de-criacao-de-peticoes-e-recursos | references/penal-pecas-processuais.md |
| 32 | `penal:32-embargos-infringentes-nulidade` | sistema-de-criacao-de-peticoes-e-recursos | references/penal-pecas-processuais.md |
| 33 | `penal:33-recurso-especial-extraordinario-criminal` | sistema-de-criacao-de-peticoes-e-recursos | references/penal-pecas-processuais.md |
| 34 | `penal:34-agravo-inadmissao-resp-re` | sistema-de-criacao-de-peticoes-e-recursos | references/penal-pecas-processuais.md |
| 35 | `penal:35-revisao-criminal` | sistema-de-criacao-de-peticoes-e-recursos | references/penal-pecas-processuais.md |
| 36 | `penal:36-defesa-primeira-fase-juri` | sistema-de-criacao-de-peticoes-e-recursos | references/penal-pecas-processuais.md |
| 37 | `penal:37-recurso-pronuncia` | sistema-de-criacao-de-peticoes-e-recursos | references/penal-pecas-processuais.md |
| 38 | `penal:38-apelacao-decisao-juri` | sistema-de-criacao-de-peticoes-e-recursos | references/penal-pecas-processuais.md |
| 39 | `penal:39-leitura-guia-mapa-beneficios` | sistema-de-criacao-de-peticoes-e-recursos | references/penal-execucao.md |
| 40 | `penal:40-conferencia-calculo-pena` | sistema-de-criacao-de-peticoes-e-recursos | references/penal-execucao.md |
| 41 | `penal:41-pedido-progressao-regime` | sistema-de-criacao-de-peticoes-e-recursos | references/penal-execucao.md |
| 42 | `penal:42-livramento-condicional` | sistema-de-criacao-de-peticoes-e-recursos | references/penal-execucao.md |
| 43 | `penal:43-remicao-pena` | sistema-de-criacao-de-peticoes-e-recursos | references/penal-execucao.md |
| 44 | `penal:44-indulto-comutacao` | sistema-de-criacao-de-peticoes-e-recursos | references/penal-execucao.md |
| 45 | `penal:45-defesa-falta-disciplinar-regressao` | sistema-de-criacao-de-peticoes-e-recursos | references/penal-execucao.md |
| 46 | `penal:46-agravo-execucao` | sistema-de-criacao-de-peticoes-e-recursos | references/penal-execucao.md |
| 47 | `penal:47-saude-transferencia-domiciliar-execucao` | sistema-de-criacao-de-peticoes-e-recursos | references/penal-execucao.md |
| 48 | `penal:48-multa-hipossuficiencia-falta-vaga` | sistema-de-criacao-de-peticoes-e-recursos | references/penal-execucao.md |
| 49 | `penal:49-extincao-pena-reabilitacao-criminal` | sistema-de-criacao-de-peticoes-e-recursos | references/penal-execucao.md |
| 50 | `penal:50-triagem-caso-criminal-novo` | sistema-de-analise-estrategica-de-casos | references/penal-estrategia-acordos-audiencia.md |
| 51 | `penal:51-calculadora-prescricao` | sistema-de-analise-estrategica-de-casos | references/penal-estrategia-acordos-audiencia.md |
| 52 | `penal:52-simulador-dosimetria` | sistema-de-analise-estrategica-de-casos | references/penal-estrategia-acordos-audiencia.md |
| 53 | `penal:53-linha-tempo-fatos-investigacao` | sistema-de-analise-estrategica-de-casos | references/penal-estrategia-acordos-audiencia.md |
| 54 | `penal:54-mapa-teses-defensivas` | sistema-de-analise-estrategica-de-casos | references/penal-estrategia-acordos-audiencia.md |
| 55 | `penal:55-advogado-diabo-visao-mp` | sistema-de-analise-estrategica-de-casos | references/penal-estrategia-acordos-audiencia.md |
| 56 | `penal:56-teses-trafico-drogas` | sistema-de-analise-estrategica-de-casos | references/penal-estrategia-acordos-audiencia.md |
| 57 | `penal:57-teses-crimes-patrimoniais-arma` | sistema-de-analise-estrategica-de-casos | references/penal-estrategia-acordos-audiencia.md |
| 58 | `penal:58-teses-estelionato-golpes-digitais` | sistema-de-analise-estrategica-de-casos | references/penal-estrategia-acordos-audiencia.md |
| 59 | `penal:59-defesa-violencia-domestica` | sistema-de-analise-estrategica-de-casos | references/penal-estrategia-acordos-audiencia.md |
| 60 | `penal:60-defesa-crimes-transito` | sistema-de-analise-estrategica-de-casos | references/penal-estrategia-acordos-audiencia.md |
| 61 | `penal:61-triagem-cabimento-acordos` | sistema-de-analise-estrategica-de-casos | references/penal-estrategia-acordos-audiencia.md |
| 62 | `penal:62-negociacao-anpp` | sistema-de-analise-estrategica-de-casos | references/penal-estrategia-acordos-audiencia.md |
| 63 | `penal:63-jecrim-transacao-suspensao-condicional` | sistema-de-analise-estrategica-de-casos | references/penal-estrategia-acordos-audiencia.md |
| 64 | `penal:64-preparacao-interrogatorio` | sistema-de-analise-estrategica-de-casos | references/penal-estrategia-acordos-audiencia.md |
| 65 | `penal:65-roteiro-audiencia-instrucao` | sistema-de-analise-estrategica-de-casos | references/penal-estrategia-acordos-audiencia.md |
| 66 | `penal:66-banco-perguntas-testemunhas-vitima` | sistema-de-analise-estrategica-de-casos | references/penal-estrategia-acordos-audiencia.md |
| 67 | `penal:67-estrategia-plenario-juri` | sistema-de-analise-estrategica-de-casos | references/penal-estrategia-acordos-audiencia.md |
| 68 | `penal:68-sustentacao-oral-memorial-relator` | sistema-de-analise-estrategica-de-casos | references/penal-estrategia-acordos-audiencia.md |
| 69 | `penal:69-simulador-audiencia-juri` | sistema-de-analise-estrategica-de-casos | references/penal-estrategia-acordos-audiencia.md |
| 70 | `penal:70-resumo-inquerito-processo-volumoso` | analise-de-provas | references/penal-provas-pesquisa-citacoes.md |
| 71 | `penal:71-auditor-cadeia-custodia` | analise-de-provas | references/penal-provas-pesquisa-citacoes.md |
| 72 | `penal:72-analise-reconhecimento-pessoas` | analise-de-provas | references/penal-provas-pesquisa-citacoes.md |
| 73 | `penal:73-legalidade-abordagem-entrada-domicilio` | analise-de-provas | references/penal-provas-pesquisa-citacoes.md |
| 74 | `penal:74-analise-prova-digital` | analise-de-provas | references/penal-provas-pesquisa-citacoes.md |
| 75 | `penal:75-comparador-depoimentos` | analise-de-provas | references/penal-provas-pesquisa-citacoes.md |
| 76 | `penal:76-leitor-laudo-pericial` | analise-de-provas | references/penal-provas-pesquisa-citacoes.md |
| 77 | `penal:77-lei-penal-tempo-fato` | analise-de-provas | references/penal-provas-pesquisa-citacoes.md |
| 78 | `penal:78-auditor-citacoes-revisor-final` | analise-de-provas | references/penal-provas-pesquisa-citacoes.md |
| 79 | `penal:79-extrator-tese-acordao` | analise-de-provas | references/penal-provas-pesquisa-citacoes.md |
| 80 | `penal:80-primeiro-atendimento-urgencia` (urgente) | organizacao-de-processos-juridicos | references/penal-atendimento-gestao.md |
| 81 | `penal:81-orientacao-familia-preso` | organizacao-de-processos-juridicos | references/penal-atendimento-gestao.md |
| 82 | `penal:82-tradutor-penal-noticia-dificil` | organizacao-de-processos-juridicos | references/penal-atendimento-gestao.md |
| 83 | `penal:83-relatorio-andamento-caso` | organizacao-de-processos-juridicos | references/penal-atendimento-gestao.md |
| 84 | `penal:84-respostas-prontas-whatsapp` | organizacao-de-processos-juridicos | references/penal-atendimento-gestao.md |
| 85 | `penal:85-precificacao-honorarios-criminais` | organizacao-de-processos-juridicos | references/penal-atendimento-gestao.md |
| 86 | `penal:86-contrato-honorarios-criminais` | organizacao-de-processos-juridicos | references/penal-atendimento-gestao.md |
| 87 | `penal:87-briefing-correspondente-estagiario` | organizacao-de-processos-juridicos | references/penal-atendimento-gestao.md |
| 88 | `penal:88-conteudo-educativo-criminal` | organizacao-de-processos-juridicos | references/penal-atendimento-gestao.md |
| 89 | `penal:89-auditor-etico-publicacao` | organizacao-de-processos-juridicos | references/penal-atendimento-gestao.md |

## Saída padrão ao acionar a biblioteca

Sempre informar:

1. agente selecionado;
2. razão da seleção;
3. agentes auxiliares necessários;
4. dados mínimos exigidos;
5. produto final esperado;
6. riscos ou lacunas;
7. próxima providência.

## Integração com Graphity

Em casos com mais de três agentes, aplicar Graphity para montar o grafo de execução:

```yaml
workflow:
  objective: [objetivo]
  nodes:
    - id: [agente]
      role: [função]
  edges:
    - from: [agente-a]
      to: [agente-b]
      relation: produces_input_for
```

## Regra final

Esta skill funciona como índice operacional e camada de roteamento dos 57 agentes jurídicos. Quando o conteúdo integral de um agente específico estiver disponível no repositório, ele deve prevalecer sobre esta descrição resumida.
