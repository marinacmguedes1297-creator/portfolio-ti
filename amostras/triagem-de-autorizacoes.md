# Amostra de requisitos — triagem de autorizações

Este é um exemplo didático, com identificadores e situações fictícios. O objetivo é mostrar como estruturo um fluxo de trabalho, suas exceções e os critérios usados para aceitar uma entrega.

## Problema

Uma equipe de autorizações precisa conferir a documentação das solicitações antes de encaminhá-las à análise técnica. O registro deve indicar por que uma solicitação voltou para complementação.

## Fluxo

A solicitação começa em **Recebida**. A triagem confere os documentos e encaminha as solicitações completas a **Em análise**. Quando falta um documento obrigatório, a solicitação passa a **Pendente de complemento**, com o motivo registrado. Após o envio do complemento, ela volta à triagem.

## Requisitos e critérios de aceite

| Requisito | Cenário ilustrativo | Resultado esperado |
| --- | --- | --- |
| R1. Conferir documentos antes de encaminhar | Solicitação fictícia DEMO-001 com todos os itens obrigatórios | A triagem encaminha para **Em análise** e registra a transição. |
| R2. Registrar a pendência | DEMO-002 com um item faltante e motivo informado | A situação muda para **Pendente de complemento** e o motivo fica visível no histórico. |
| R3. Exigir justificativa | Operador tenta marcar DEMO-003 como pendente com motivo em branco | O sistema pede o preenchimento do motivo e conserva o estado anterior. |
| R4. Reavaliar após complemento | O documento faltante chega para DEMO-002 | A solicitação volta à triagem, com a pendência e o complemento preservados no histórico. |

## Pontos para fechar com a equipe

- A lista de documentos obrigatórios varia por tipo de solicitação?
- Quem pode encaminhar para análise e corrigir um registro?
- Qual evento inicia a contagem do prazo de atendimento?

## Indicadores do fluxo

O painel pode acompanhar volume recebido, percentual com pendência de documentação e tempo mediano até o encaminhamento. Para definir cada indicador, é preciso combinar com a equipe o período, o estado inicial e o tratamento das solicitações reabertas.
