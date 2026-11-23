---
name: calculadora-rtc-regime-regular
description: Calculadora oficial da Reforma Tributária do Consumo (LC 214/2025) para o regime regular. Calcula CBS, IBS e Imposto Seletivo por item de nota fiscal, apura a base de cálculo unificada da NF-e, NFC-e e NFS-e, consulta CST, cClassTrib, NCM, NBS, fundamentações legais e alíquotas de referência, e gera ou valida o XML dos grupos de tributação. Use quando o usuário pedir cálculo de CBS, IBS ou IS, simulação de tributação de uma operação, conferência de cClassTrib ou CST, memória de cálculo de nota fiscal, parecer ou planejamento que dependa do valor desses tributos, ou validação do grupo IBSCBS em XML.
---

# Calculadora RTC: Regime Regular

API REST oficial (Receita Federal e Serpro, licença MIT) que executa o cálculo da CBS, do IBS e do Imposto Seletivo nas operações do regime geral. O código completo está em `app/` e roda localmente, sem depender de serviço externo depois de compilado.

## Quando usar

1. Calcular CBS, IBS (parcela estadual e municipal) e IS de uma operação, item a item, com memória de cálculo.
2. Conferir se um par NCM ou NBS e cClassTrib é admitido e qual redução de alíquota se aplica.
3. Apurar a base de cálculo unificada (baseRG, baseIS, baseSN) de NF-e, NFC-e ou NFS-e em um ano de transição.
4. Gerar o XML do grupo de tributação e validá-lo contra o XSD oficial.
5. Fundamentar parecer, planejamento tributário ou impugnação com números reproduzíveis e com a fundamentação legal que a própria base oficial associa a cada cClassTrib.

Para contribuinte optante pelo Simples Nacional, use a skill `calculadora-rtc-simples-nacional`. Para imprimir o DANFSe de uma NFS-e, use `calculadora-rtc-gerador-danfse`.

## Como subir a API

Requisito: Java 25 (verifique com `java -version`). O Maven Wrapper baixa o Maven na primeira execução, portanto exige acesso à internet nesse momento.

Execute tudo a partir de `app/`:

```bash
cd app
mkdir -p ./calculadora/db
./mvnw flyway:migrate -Dflyway.configFiles=./flyway/flyway-pro.conf --batch-mode --errors
./mvnw clean package -DskipTests
java -Dspring.profiles.active=offline -jar target/api-regime-geral.jar &
```

O passo do Flyway é obrigatório: ele gera `./calculadora/db/calculadora-pro.db` (SQLite, aberto somente para leitura). Sem esse arquivo o perfil `offline` não inicia. Aguarde a aplicação responder em `http://localhost:8080/api` antes de enviar requisições. O Swagger fica em `http://localhost:8080/api/swagger-ui.html`.

Se o ambiente tiver Java inferior a 25, informe o usuário e não tente contornar alterando o `pom.xml`.

## Endpoints principais

Prefixo: `http://localhost:8080/api/calculadora`

| Finalidade | Método e caminho |
|---|---|
| Cálculo que falha inteiro no primeiro erro | `POST /regime-geral` |
| Cálculo com erros por item, sem interromper os demais | `POST /observabilidade/regime-geral` |
| Descrição de código de erro | `GET /observabilidade/erros?codigo=REG-011` |
| Base unificada NF-e e NFC-e | `POST /base-calculo/base-calculo-unificada` |
| Base unificada NFS-e | `POST /base-calculo/base-calculo-unificada-nfse` |
| Geração do XML | `POST /xml/generate?tipo=nfe` |
| Validação do XML | `POST /xml/validate?tipo=nfe&subtipo=grupo` (ou `subtipo=nota`) |
| CST e cClassTrib | `GET /dados-abertos/situacoes-tributarias/cbs-ibs`, `GET /dados-abertos/classificacoes-tributarias/...` |
| Fundamentações legais | `GET /dados-abertos/fundamentacoes-legais?data=AAAA-MM-DD` |
| NCM e NBS | `GET /dados-abertos/ncm`, `GET /dados-abertos/nbs` |
| Alíquotas de referência | `GET /dados-abertos/aliquota-uniao`, `/aliquota-uf`, `/aliquota-municipio` |

Exemplos completos de entrada e saída estão em `app/docs/exemplos.md`. As decisões de arquitetura (precisão numérica, tratamento de erros, cálculo por expressão) estão em `app/docs/adr/`.

## Regras que mudam o resultado

1. **Data do fato gerador.** Use `dhFatoGerador` (o campo `dataHoraEmissao` está obsoleto). Toda vigência de tabela é resolvida por essa data.
2. **Alíquotas nominais.** Antes de 2027 o campo `aliquotasNominais` é proibido e a API usa as alíquotas de referência cadastradas (só existem para 2026). A partir de 2027 ele é obrigatório; o item sai como `CALCULO_SIMULADO` e o header `x-warning-dados-simulados` explica o motivo. Nunca apresente um resultado simulado como valor definitivo.
3. **Estado de cada item.** Na rota de observabilidade a resposta é HTTP 200 mesmo com itens em erro. Leia `estadoItem` (`CALCULADO`, `CALCULO_SIMULADO`, `INCONSISTENCIA_ENTRADA`, `NAO_IMPLEMENTADO`, `FALHA_TECNICA`). Os totais somam apenas os itens calculados.
4. **Rota estrita.** `POST /regime-geral` rejeita a operação inteira com HTTP 422 se um único item estiver inconsistente. É essa resposta, e não a da observabilidade, que alimenta `POST /xml/generate`.
5. **Imposto Seletivo.** Quando o item tem IS, a base da CBS e do IBS é derivada da base do IS somada ao próprio IS.

## Fluxo recomendado

1. Monte a operação a partir dos dados que o usuário forneceu. Não invente NCM, NBS, CST, cClassTrib, município ou alíquota: se faltar dado, pergunte.
2. Antes do cálculo, confirme o cClassTrib em `/dados-abertos/classificacoes-tributarias/cbs-ibs/class-trib/{codigo}?data=...` e a fundamentação legal correspondente.
3. Envie primeiro à rota de observabilidade para ver todos os erros de uma vez; corrija e, se precisar do XML, reenvie à rota estrita.
4. Apresente ao usuário, por item: base de cálculo, alíquota nominal, percentual de redução, alíquota efetiva, valor de CBS, IBS UF, IBS municipal e IS, o `estadoItem` e a fundamentação legal. Reproduza a `memoriaCalculo` quando o resultado for usado em peça ou parecer.
5. Se a resposta trouxer código de erro, consulte `/observabilidade/erros?codigo=...` e explique a causa em linguagem clara.

## Exemplo mínimo

```bash
curl -s -X POST http://localhost:8080/api/calculadora/observabilidade/regime-geral \
  -H 'Content-Type: application/json' -d '{
  "id": "op-1", "versao": "1.0.0",
  "dhFatoGerador": "2027-03-10T10:00:00-03:00",
  "municipio": 4314902, "uf": "RS",
  "itens": [{
    "numero": 1, "nbs": "122011200", "cst": "200", "cClassTrib": "200028",
    "baseCalculo": 1200.00,
    "aliquotasNominais": { "cbs": 8.8, "ibsEstadual": 0.05, "ibsMunicipal": 0.05 }
  }]
}'
```

Resultado esperado: redução de 60%, CBS de 42.24 e IBS de 0.48, com `estadoItem` igual a `CALCULO_SIMULADO`.

## Encerramento

Ao terminar, encerre o processo Java que você iniciou (`kill %1` ou pelo PID).
