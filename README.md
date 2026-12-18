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

## Próximos passos

1. Testar e-mail e telefone nulos.
2. Criar testes MUnit.
3. Ler clientes do MySQL local do Lab 00.
4. Expor ou consumir uma API de integração.
5. Enviar para uma org Salesforce de estudo com OAuth 2.0 e upsert por `External_Id__c`.

> Nenhum dado sensível deve ser versionado neste repositório.
