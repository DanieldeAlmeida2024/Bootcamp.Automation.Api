# Testes automatizados de API — Cypress

Laboratório de testes HTTP e contratos de autenticação com Cypress, Node.js e JavaScript. Os cenários utilizam uma API de demonstração local com contas fictícias e respostas previsíveis.

## Preparação e execução

```bash
npm ci
npm test
```

O comando `npm test` valida o contrato HTTP da API de demonstração em porta efêmera, sem depender de serviço externo.

Para executar os cenários Cypress:

```bash
npm run demo:api
```

Em outro terminal:

```bash
npm run test:cypress
```

O serviço de demonstração é iniciado na porta local `3009`.

Se precisar de outra porta, defina `PORT` no terminal da API e `CYPRESS_BASE_URL` no terminal do Cypress com o mesmo endereço local. No PowerShell, use estes dois comandos em terminais separados.

```powershell
$env:PORT = '3010'
npm run demo:api
```

```powershell
$env:CYPRESS_BASE_URL = 'http://127.0.0.1:3010'
npm run test:cypress
```

## Cenários automatizados

- Disponibilidade do serviço (liveness).
- Login sintético com credenciais válidas.
- Rejeição de senha incorreta.
- Tratamento de corpo de requisição malformado.
- Verificação de que respostas de erro não expõem token.

O token emitido pela demonstração não é um mecanismo de autenticação para produção. O GitHub Actions executa os testes deste laboratório; integrações com sistemas reais exigem ambiente próprio de homologação.

## Documentação

[Requisitos](docs/REQUISITOS.md) · [Arquitetura](docs/ARQUITETURA.md) · [UML](docs/UML.puml) · [Plano de testes](docs/PLANO_TESTES.md) · [Guia de manutenção](AGENTS.md).

## Reprodutibilidade e limites da API demonstrativa

O código-fonte, o `package.json` e o `package-lock.json` são versionados; `node_modules/` deixou de ser rastreado na revisão atual. O CI executa `npm ci` e reprova qualquer tentativa de adicionar novamente arquivos de dependências ao Git.

A API fictícia de login aceita no máximo **8 KiB** de corpo HTTP. Mensagens acima desse orçamento recebem **413** e não geram token; JSON inválido continua respondendo **400** e credenciais incorretas **401**. As credenciais e o token são exemplos didáticos, não autenticação para aplicações reais.

A limpeza não apaga versões anteriores do histórico Git. Os testes sem dependência externa e os cenários Cypress usam somente a API HTTP local.

## Modelagem específica do exercício

[Especificação dos cenários](docs/projeto/ESPECIFICACAO.md) · [Matriz histórica de casos](docs/testes/PLANO_DE_TESTES.md) · [Diagramas UML próprios](docs/uml/README.md).

Esses documentos preservam a modelagem do exercício original. Os resultados atuais dos testes executados em CI e os critérios vigentes estão em [Plano de testes](docs/PLANO_TESTES.md).
