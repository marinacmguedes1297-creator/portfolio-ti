# Declaração operacional editável

Uma declaração de conclusão de serviços precisa permitir correções na tela e refletir esses ajustes no PDF gerado. Os valores proporcionais dependem dos dados informados para o fechamento.

## Minha contribuição

Trabalhei na edição da declaração e nas regras de cálculo proporcional. A solução conecta os campos editáveis da tela ao cálculo e ao modelo do documento.

## Regra e validação

- O texto alterado na tela deve ser preservado na declaração.
- Uma mudança na quantidade realizada deve atualizar os valores proporcionais.
- O PDF deve exibir o texto revisado e os valores recalculados.

## Resultado

O PDF passou a refletir as edições e os valores recalculados. Os testes versionados cobrem a preservação do texto e o recálculo após alterações manuais.

**Ferramentas** — Python, FastAPI, JavaScript e Jinja2.
