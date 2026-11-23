---
name: calculadora-rtc-gerador-danfse
description: Gerador oficial do DANFSe (Documento Auxiliar da NFS-e) em PDF a partir do XML de uma NFS-e do padrão nacional, conforme a NT 008 SE/CGNFS-e. Use quando o usuário enviar o XML de uma NFS-e e pedir o PDF, a impressão, a representação gráfica ou o DANFSe da nota, inclusive marcada como substituída ou cancelada, com ou sem canhoto.
---

# Gerador de DANFSe

Serviço HTTP em Go (Receita Federal e Serpro, licença MIT) que recebe o XML de uma NFS-e e devolve o DANFSe em PDF. O código está em `app/` e o leiaute segue a nota técnica em `app/docs/nt-008-se-cgnfse-danfse-20260714-v1-02.pdf`.

## Quando usar

1. Gerar o PDF de uma NFS-e a partir do XML autorizado.
2. Gerar a versão com tarja de nota substituída ou cancelada.
3. Juntar o DANFSe a uma peça, laudo ou parecer como prova documental da operação.

## Como subir o serviço

Requisito: Go na versão exigida em `app/go.mod`. Se o Go instalado for mais antigo, o próprio `go` baixa o toolchain correto quando há acesso à internet.

```bash
cd app
SERVER_PORT=8081 go run ./cmd/danfse &
```

Use a porta 8081 para não conflitar com a calculadora do regime regular, que ocupa a 8080. Confirme que está pronto com `curl -s http://localhost:8081/health/ready`, que deve devolver `{"status":"ok"}`.

Alternativa com binário: `go build -o bin/danfse-service ./cmd/danfse` e depois `SERVER_PORT=8081 ./bin/danfse-service &`.

## Gerar o PDF

```bash
curl -s -X POST "http://localhost:8081/api/danfse" \
  -H "Content-Type: application/xml" \
  --data-binary @/caminho/da/nfse.xml \
  -o danfse.pdf
```

Parâmetros opcionais na query:

- `stc`: situação da nota. `0` válida (padrão), `1` substituída, `2` cancelada.
- `canhoto`: `true` (padrão) ou `false` para omitir o canhoto.

Limite padrão do XML: 5 MiB, ajustável por `XML_MAX_SIZE_BYTES` (teto de 32 MiB).

## Erros

Entrada inválida (XML malformado, `stc` fora do domínio) retorna HTTP 400 com mensagem para o cliente. Hoje alguns erros internos também saem como 400; se a mensagem não explicar a causa, verifique se o XML é realmente uma NFS-e do padrão nacional antes de concluir que o arquivo está com defeito.

O serviço não registra em log o conteúdo do XML nem do PDF, o que permite processar notas de clientes sem expor dados fiscais nos logs.

## Fluxo recomendado

1. Confirme que o arquivo recebido é o XML da NFS-e e não o da DPS. Não altere o conteúdo do XML.
2. Pergunte a situação da nota se o usuário não informou e houver indício de cancelamento ou substituição.
3. Gere o PDF, confira que o arquivo não está vazio (`file danfse.pdf` deve indicar PDF) e entregue o caminho ao usuário.
4. Encerre o processo do serviço ao terminar.

## Outras informações

O Swagger está em `http://localhost:8081/api/swagger-ui/index.html`. Configuração de logs, health checks e OpenTelemetry está detalhada em `app/README.md`; as decisões de arquitetura, em `app/docs/adr/`.
