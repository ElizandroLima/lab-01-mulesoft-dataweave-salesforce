# Lab 01 — IA para codificar com MuleSoft e DataWeave

Laboratório de estudo de Elizandro Santos de Lima para praticar o uso de IA na codificação com revisão sênior: pedido estruturado em contexto, tarefa, restrições, formato e verificação; código gerado revisado linha por linha e testado antes de ser aceito.

## Objetivo desta etapa

Ler um cliente do MySQL local do Lab 00 e transformar os dados para o formato do objeto **Account** do Salesforce usando **DataWeave 2.0** no Anypoint Studio.

## Organização do projeto

- `src/main/mule/global.xml` — conexões compartilhadas, incluindo o `Database_Config`.
- `src/main/mule/common.xml` — sub-flow reutilizável `transformar-cliente-account`.
- `src/main/mule/lab-01-mysql.xml` — fluxo que lê o cliente do MySQL.
- `src/main/mule/lab-01.xml` — fluxo inicial com dados fixos, mantido para comparação.

## Fluxo MySQL

`Scheduler → Database Select → Transform Message (vars.entrada) → Flow Reference (transformar-cliente-account) → Logger`

A consulta usa SQL parametrizado com `:codigo` para ler o cliente `CLI-1001` da tabela `clientes`.

## Regras da transformação

- Mapear `razao_social` para `razaoSocial` e remover espaços das extremidades.
- Mapear `codigo` para `External_Id__c`, base para idempotência em um futuro upsert.
- Mapear `cnpj` para `documento` e manter somente os dígitos no `CNPJ__c`.
- Normalizar o e-mail para minúsculas.
- Preservar telefone e e-mail nulos, sem inventar valores.
- Converter `ativo` para o tipo booleano esperado em `Active__c`.

## Resultado validado

O caso normal foi executado localmente no Anypoint Studio, com Mule Server 4.13.2 EE, produzindo `Name`, `External_Id__c`, `CNPJ__c`, `Email__c`, `Phone` e `Active__c` conforme o esperado.

A transformação foi extraída para o sub-flow reutilizável `transformar-cliente-account`, sem mudar o resultado do fluxo principal.

- Leitura de um cliente (`CLI-1001`) do MySQL local do Lab 00 (`127.0.0.1:3307/lab_devops`) via Database Connector, com SQL parametrizado (`:codigo`) no fluxo `lab-01-mysql-flow`.
- Conexão centralizada em `global.xml` (`Database_Config`) com placeholders `${db.*}`; valores reais só em `db.local.properties`, ignorado pelo Git. O repositório traz apenas `db.local.properties.example`, sem senha.
- Sub-flow `transformar-cliente-account` movido para `common.xml` e reutilizado pelo fluxo MySQL; a suíte MUnit segue 2/2 (caso normal e e-mail/telefone nulos).

## Testes MUnit

A suíte `src/test/munit/lab-01-test-suite.xml` cobre a transformação com 2 testes e 10 assertions:

- **Cliente normal:** razão social sem espaços nas extremidades, código em `External_Id__c`, CNPJ somente com dígitos, e-mail em minúsculas, telefone nulo preservado e `Active__c` booleano.
- **E-mail e telefone nulos:** `Email__c` e `Phone` permanecem `null`, sem valores inventados, mantendo o nome sem espaços e `Active__c` booleano.

Resultado no Anypoint Studio: **Run 2/2, Errors 0, Failures 0**.

## Próximos passos

1. Tratar cliente não encontrado.
2. Ler todos os clientes.
3. Expor ou consumir uma API de integração.
4. Enviar para uma org Salesforce de estudo com OAuth 2.0 e upsert por `External_Id__c`.

> Nenhum dado sensível deve ser versionado neste repositório.

