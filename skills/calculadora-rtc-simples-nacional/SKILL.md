---
name: calculadora-rtc-simples-nacional
description: Calculadora oficial da Reforma Tributária do Consumo (LC 214/2025) para contribuintes do Simples Nacional. Calcula CBS e IBS por item a partir da atividade do Simples (cAtivSN), do cClassTrib e das alíquotas efetivas do contribuinte por anexo, inclusive fator r, sublimite, ISS na NFS-e e compras governamentais. Use quando o usuário pedir cálculo de CBS ou IBS de ME, EPP ou MEI, simulação de nota fiscal de optante do Simples, comparação entre recolher IBS e CBS dentro ou fora do Simples, consulta das atividades do Simples vigentes ou explicação de erros VSN.
---

# Calculadora RTC: Simples Nacional

API REST oficial (Receita Federal e Serpro, licença MIT) que calcula a CBS e o IBS nas operações de contribuintes do Simples Nacional, conforme a LC 214/2025 e a NT 2026.005. O código completo está em `app/`.

## Quando usar

1. Calcular CBS e IBS de uma NF-e, NFC-e, CT-e ou NFS-e emitida por optante do Simples.
2. Escolher o par de alíquotas correto por anexo, considerando fator r (atividade 09), impedimento por sublimite e redistribuição do ISS.
3. Simular o efeito de o contribuinte optar por apurar IBS e CBS pelo regime regular (`tpRegimeIBSCBS` ou `regApIBSCBSSN`) e comparar com o cálculo dentro do Simples.
4. Listar as atividades do Simples vigentes em uma data, com anexo, documento e cClassTrib admitidos.

Para contribuinte do regime regular, use `calculadora-rtc-regime-regular`.

## Como subir a API

Requisito: Java 25. Este projeto não traz os scripts do banco; eles vêm da skill do regime regular, que deve estar instalada ao lado.

Execute a partir de `app/`:

```bash
cd app
cp -r ../../calculadora-rtc-regime-regular/app/flyway ./flyway
mkdir -p ./calculadora/db
./mvnw flyway:migrate -Dflyway.configFiles=./flyway/flyway-pro.conf --batch-mode --errors
./mvnw clean package -DskipTests
java -Dspring.profiles.active=offline -jar target/api-simples-nacional.jar &
```

A API responde em `http://localhost:8082/api`, o Swagger em `http://localhost:8082/api/swagger-ui.html` e as métricas em `http://localhost:9103/metrics`. A porta é diferente da do regime regular (8080), então as duas podem rodar juntas.

## Endpoints

Prefixo: `http://localhost:8082/api`

| Finalidade | Método e caminho |
|---|---|
| Cálculo não assistido, todos os documentos (contrato atual) | `POST /calculadora/observabilidade/simples-nacional/nao-assistido` |
| Cálculo clássico com alíquota por item (obsoleto, mantido por compatibilidade) | `POST /calculadora/observabilidade/simples-nacional` |
| Descrição de erro `VSN-` | `GET /calculadora/observabilidade/simples-nacional/erros?codigo=VSN-001` |
| Atividades vigentes, com filtros `anexos`, `tpDoc` e cClassTrib | `GET /calculadora/simples-nacional/atividades?data=AAAA-MM-DD` |
| Atividade por código | `GET /calculadora/simples-nacional/atividades/{codigo}?data=AAAA-MM-DD` |
| Versão da aplicação e da base | `GET /versao` |

Atenção: o arquivo `app/docs/exemplos.md` deste projeto reproduz por engano os exemplos do regime regular. Use o contrato descrito abaixo e o Swagger como referência. As decisões técnicas, inclusive o modelo do fator r, estão em `app/docs/adr/`.

## Contrato do cálculo não assistido

Campos da operação:

- `data` (AAAA-MM-DD): fato gerador; rege todas as vigências.
- `tpDoc`: 55, 65, 57, 67, 63, 93 ou 62 (documentos com CRT) ou 91 (NFS-e).
- Documentos com CRT: `CRT` obrigatório (1 Simples, 2 excesso de sublimite, 3 regime normal, 4 MEI) e `tpRegimeIBSCBS` opcional (1 optou pelo regime regular do IBS e da CBS, 2 opção pelo Simples pendente).
- NFS-e: `opSimpNac` obrigatório (1 não optante, 2 MEI, 3 ME/EPP, 4 opção pendente); `regApIBSCBSSN` e `regApTribSN` obrigatórios com `opSimpNac` 3 ou 4. `CRT` é proibido.
- `tpEnteGov` (1 União, 2 Estado, 3 DF, 4 Município) quando o adquirente é ente público; aplica a toda a operação o deslocamento de alíquotas dos arts. 372 e 473 da LC 214/2025.
- `aliquotasEfetivas`: linha do contribuinte no período, em pontos percentuais e como texto. Contém `fatorR` (exigido se algum item tiver atividade 09), `impedimentoSublimite`, `anexoI` e `anexoII` com `pCBSSN` e `pIBSSN`, e `anexoIII`, `anexoIV` e `anexoV` com o mesmo par e, opcionalmente, `semRedistribuicaoISS`.
- `itens`: um ou mais; na NFS-e exatamente um.

Campos do item: `numero`, `cAtivSN` (dois dígitos), `cClassTrib` (obrigatório), `ncm` ou `nbs` (nunca os dois), `baseCalculo` (texto, formato 13v2, sem o IS), `valorImpostoSeletivo` (obrigatório nos documentos com CRT, "0.00" quando não houver) e, na NFS-e, `tribISSQN`, `tpRetISSQN` e `tpBM`.

Valores numéricos são enviados como texto para preservar a precisão. Item com `cAtivSN` ausente, desconhecido ou não admitido no documento sai como `NAO_CALCULADO`, sem erro: verifique sempre o estado de cada item.

## Exemplo

```bash
curl -s -X POST http://localhost:8082/api/calculadora/observabilidade/simples-nacional/nao-assistido \
  -H 'Content-Type: application/json' -d '{
  "id": "op-1", "versao": "3.0.0", "data": "2027-03-15",
  "tpDoc": "55", "CRT": "1",
  "aliquotasEfetivas": {
    "fatorR": true, "impedimentoSublimite": false,
    "anexoI":  { "pCBSSN": "1.1612", "pIBSSN": "0.0129" },
    "anexoII": { "pCBSSN": "1.1184", "pIBSSN": "0.0121" },
    "anexoIII": { "pCBSSN": "2.2154", "pIBSSN": "0.0257",
                  "semRedistribuicaoISS": { "pCBSSN": "1.99", "pIBSSN": "0.0231" } },
    "anexoIV": { "pCBSSN": "2.0119", "pIBSSN": "0.022",
                 "semRedistribuicaoISS": { "pCBSSN": "1.85", "pIBSSN": "0.0202" } },
    "anexoV":  { "pCBSSN": "3.2534", "pIBSSN": "0.0363" }
  },
  "itens": [{ "numero": 1, "cAtivSN": "01", "cClassTrib": "000001",
              "ncm": "22030000", "baseCalculo": "10000.00", "valorImpostoSeletivo": "0.00" }]
}'
```

As alíquotas acima são as do caso de teste oficial e servem apenas de ilustração. Em trabalho real, peça ao usuário as alíquotas efetivas do PGDAS-D do período; não as estime.

## Fluxo recomendado

1. Identifique o documento, o regime declarado (CRT ou opSimpNac) e a atividade de cada item. Confirme a atividade em `/calculadora/simples-nacional/atividades/{codigo}?data=...`.
2. Obtenha do usuário as alíquotas efetivas por anexo. Se faltarem, pergunte.
3. Envie o cálculo, leia o estado de cada item e, havendo código `VSN-`, consulte a descrição antes de explicar ao usuário.
4. Apresente por item: atividade, anexo e par de alíquotas aplicado, base, CBS e IBS, e o motivo de qualquer item não calculado.

## Encerramento

Ao terminar, encerre o processo Java que você iniciou.
