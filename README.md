# Lab 01 — IA para codificar com MuleSoft e DataWeave

Laboratório de estudo de Elizandro Santos de Lima para praticar o uso de IA na codificação com revisão sênior: pedido estruturado em contexto, tarefa, restrições, formato e verificação; código gerado revisado linha por linha e testado antes de ser aceito.

## Objetivo desta etapa

Transformar um payload JSON de cliente externo para o formato do objeto **Account** do Salesforce usando **DataWeave 2.0** no Anypoint Studio.

## Fluxo atual

Scheduler → Logger init → Transform Message (vars.entrada) → Transform Message (vars.dadosTransformados) → Logger

## Regras da transformação

- Remover espaços das extremidades da razão social.
- Mapear o código do cliente para `External_Id__c`, base para idempotência em um futuro upsert.
- Manter somente os dígitos do CNPJ.
- Normalizar o e-mail para minúsculas.
- Preservar telefone e e-mail nulos, sem inventar valores.
- Preservar o tipo booleano do campo ativo.

## Resultado validado

O caso normal foi executado localmente no Anypoint Studio, com Mule Server 4.13.2 EE, produzindo `Name`, `External_Id__c`, `CNPJ__c`, `Email__c`, `Phone` e `Active__c` conforme o esperado.

Também foi validado o caso com e-mail e telefone nulos: a saída manteve `Email__c: null` e `Phone: null`, sem inventar valores e sem quebrar a transformação.

## Próximos passos

1. Criar testes MUnit.
2. Ler clientes do MySQL local do Lab 00.
3. Expor ou consumir uma API de integração.
4. Enviar para uma org Salesforce de estudo com OAuth 2.0 e upsert por `External_Id__c`.

> Nenhum dado sensível deve ser versionado neste repositório.

## Resultado validado

O caso normal foi executado localmente no Anypoint Studio, com Mule Server
4.13.2 EE, produzindo `Name`, `External_Id__c`, `CNPJ__c`, `Email__c`,
`Phone` e `Active__c` conforme o esperado.

A transformação foi extraída para o sub-flow reutilizável
`transformar-cliente-account`, sem mudar o resultado do fluxo principal.

## Testes MUnit

A suite `src/test/munit/lab-01-test-suite.xml` cobre a transformação com
2 testes e 10 assertions:

- **Cliente normal:** razão social sem espaços nas extremidades, código em
  `External_Id__c`, CNPJ somente com dígitos, e-mail em minúsculas, telefone
  nulo preservado e `Active__c` booleano.
- **E-mail e telefone nulos:** `Email__c` e `Phone` permanecem `null`, sem
  valores inventados, mantendo o nome sem espaços e `Active__c` booleano.

Resultado no Anypoint Studio: **Run 2/2, Errors 0, Failures 0**.

## Próximos passos

1. Ler clientes do MySQL local do Lab 00.
2. Expor ou consumir uma API de integração.
3. Enviar para uma org Salesforce de estudo com OAuth 2.0 e upsert por
   `External_Id__c`.
