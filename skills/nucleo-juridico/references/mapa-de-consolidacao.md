# Mapa de consolidação (24.11.2026)

Registro do que foi feito com cada prompt e com cada skill na revisão de protocolos de 24.11.2026.

## Prompts recebidos

| Prompt | Destino |
|---|---|
| Prompt Mestre (Núcleo Jurídico) | `nucleo-juridico/SKILL.md` |
| Cérebro Jurídico | `references/metodo-analitico.md` (o papel de núcleo central passou ao Prompt Mestre) |
| 21 prompts de área (Cível, Criminal, Trabalhista, Previdenciário etc.) | `references/areas/*.md`, apenas com escopo, pontos de verificação, blocos próprios, quadros próprios e cautelas específicas |
| Cível e Fiscal | `references/areas/execucao-fiscal.md` (a parte cível repete o módulo Cível) |
| Contratos | `references/areas/contratos.md` |
| Juiz, Caçador de Jurisprudência, Recursos aos Tribunais Superiores, Audiências/Júri/Sustentação, Assistente Jurídica | `references/funcoes/*.md` |
| Lexa | skill própria `lexa-retratos-ia` |
| Produtor de Conteúdo (Theo) | skill própria `theo-conteudo-juridico` |

Elementos descartados dos prompts por conflito com o Núcleo: mensagem inicial, perguntas iniciais fixas, pergunta padronizada de encerramento, regras de segurança e de linguagem genéricas (substituídas pelos itens 1, 2, 6, 9 e 10 do Núcleo).

Observação: o PDF de Direito Criminal tem a acentuação corrompida na camada de texto; o módulo foi transcrito a partir da imagem das páginas.

## Skills do repositório

| Skill | Situação |
|---|---|
| `analise-de-provas` | Removida; conteúdo incorporado a `advogado-revisor-de-provas` |
| `analise-completa-de-processos-juridicos-com-ia` | Removida; modelo genérico substituído pelo Núcleo (item 8, análise de autos) |
| `sistema-de-analise-estrategica-de-casos` | Removida; substituída pelo Núcleo (itens 5, 7 e 8) |
| `sistema-de-criacao-de-peticoes-e-recursos` | Removida; substituída pelo Núcleo (item 8, peça e recurso) |
| `advogado-revisor-de-provas` | Mantida e ampliada; subordinada ao Núcleo; formatação remetida ao item 12 |
| `firac` | Mantida; síntese reposicionada após o endereçamento e sem marcadores de produção na versão protocolável; metadados ajustados ao padrão de skill |
| `graphity` | Mantida; roteamento jurídico redirecionado ao Núcleo |
| `agentes-juridicos-57` | Mantida como índice; subordinada ao Núcleo e aos módulos |
| `blindagem-da-peticao` | Mantida; subordinada ao Núcleo |
| `organizacao-de-processos-juridicos` | Mantida sem alteração (rotina do escritório, sem sobreposição com o Núcleo) |
