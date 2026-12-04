# Produção e transferência de equipes

Em uma operação de reciclagem, colaboradores podem mudar de mesa ao longo do dia. O sistema precisa preservar a produção acumulada da pessoa e o peso efetivamente medido em cada mesa.

## Minha contribuição

Contribuí para implementar a pesagem de cargas e as metas acumuladas de produção. Trabalhei nos testes do fluxo de transferência de colaboradores entre mesas de separação.

## Regra e validação

- Ao transferir uma pessoa, o total produzido no dia acompanha o colaborador.
- A pesagem física já registrada permanece na mesa em que foi medida.
- Se duas transferências forem solicitadas ao mesmo tempo, o sistema mantém apenas uma alocação ativa.

## Resultado

A melhoria foi publicada. Os testes registrados conferiram a preservação da produção acumulada e do vínculo das pesagens com as mesas de origem, inclusive em cenários de transferência concorrente.

**Ferramentas** — Python, FastAPI, PostgreSQL e pytest.
