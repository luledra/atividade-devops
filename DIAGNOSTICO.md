# Diagnóstico

## Agente e modelo
OpenCode, Big Pickle.

## Trecho do log entregue ao agente
FAILED tests/test_relatorio.py::test_pedido_feito_a_noite_conta_no_dia_da_loja - AssertionError: assert {'2026-03-02': 4990} == {'2026-03-01': 4990}

## Causa apontada pelo agente
Na função `data_do_pedido(criado_em: int) -> str` do arquivo `loja/relatorio.py`, a função `datetime.fromtimestamp()` é chamada sem passar o fuso horário como parâmetro. Nesse caso, por padrão, é utilizado o fuso horário da máquina onde o código está executando. Ao rodar os testes localmente, o fuso horário da máquina é o de America/Fortaleza (UTC-3), e por isso no teste `test_pedido_feito_a_noite_conta_no_dia_da_loja()` a data "2026-03-02 01:30" vira "2026-03-01 22:30" (diminui 3 horas, que é o comportamento esperado pelo teste), e o teste passa. Porém, no runner do GitHub, o fuso horário é o UTC, que mantém a data como "2026-03-02 01:30", e o teste falha.

## A causa estava certa?
Sim, fiz uma rápida pesquisa e verifiquei que o fuso horário padrão dos runners do GitHub é o UTC, enquanto que o fuso horário de Campina Grande é o da região de America/Fortaleza. Depois, verifiquei o retorno da função `datetime.fromtimestamp()` quando não é passado nenhum fuso horário, ao passar `tz=ZoneInfo("America/Fortaleza")` e ao passar `tz=ZoneInfo("UTC")` e confirmei o comportamento relatado pelo agente.

## Correção aplicada
No arquivo `loja/relatorio.py` foi criada a constante `FUSO_LOJA = ZoneInfo("America/Fortaleza")`, com o fuso horário de Campina Grande, e a função `data_do_pedido(criado_em: int) -> str` foi alterada para passar a constante criada como parâmetro na função que converte o timestamp: `datetime.fromtimestamp(criado_em, tz=FUSO_LOJA)`. Assim, não é mais considerado o fuso horário local da máquina, e o código apresenta o mesmo comportamento em qualquer máquina.
