# Renovação de pacotes e fechamento de atendimento

A renovação de um pacote de serviços depende da ordem de cobrança e do ciclo corretos. O fluxo precisa vincular o pagamento ao fechamento do atendimento e restringir o acesso aos registros de cada empresa.

## Minha contribuição

Atuei na renovação de pacotes de clientes fixos e contribuí para as regras de acesso por empresa.

## Regra e validação

- O pagamento e o fechamento da ordem de serviço fazem parte da mesma transação.
- Uma tentativa de usar o ciclo anterior deve ser bloqueada quando a ordem exige o ciclo da renovação.
- Os testes versionados verificam a associação com a ordem de cobrança e a finalização dentro do fluxo transacional.

## Resultado

O fluxo passou a registrar o pagamento e o fechamento da ordem em conjunto, com bloqueio do ciclo anterior no cenário de renovação.

**Ferramentas** — Python, FastAPI, SQL e PostgreSQL.
