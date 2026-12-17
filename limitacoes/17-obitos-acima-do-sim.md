# 17. Óbitos no SIH acima do possível pelo SIM

**Campos:** `MORTE`, `COBRANCA`

## O que acontece

Parte das AIH com `MORTE` = 1 não corresponde, ao que tudo indica, a uma morte. Em alguns hospitais, os óbitos obstétricos de um ano são muito mais numerosos do que todas as mortes de mulheres de 10 a 49 anos, por qualquer causa, que o SIM atribui ao mesmo estabelecimento no mesmo ano e no anterior.

Nas internações obstétricas de 2015 a 2025, comparamos os 4.953 pares de estabelecimento e ano com algum óbito. Em 72 deles, de 42 estabelecimentos, o SIH passa do SIM em 3 ou mais óbitos. Eles somam 861 óbitos, 8,4% dos 10.265 do período, dos quais 727 acima do máximo possível pelo SIM. A concentração é regional:

| Região | Óbitos obstétricos no SIH | Em estabelecimento-ano incompatível com o SIM | % |
| --- | --- | --- | --- |
| Norte | 1.627 | 354 | 21,8 |
| Centro-Oeste | 1.024 | 186 | 18,2 |
| Nordeste | 3.289 | 199 | 6,1 |
| Sul | 930 | 39 | 4,2 |
| Sudeste | 3.395 | 83 | 2,4 |

Os estabelecimentos aparecem só por UF e ano, sem o código CNES. A nota mostra que os dados não são compatíveis com o SIM, não o motivo, e não cabe apontar hospitais num repositório público.

Os cinco maiores excessos, uma linha por hospital e ano:

| UF | Ano da competência | Óbitos obstétricos no SIH | Mortes de mulheres de 10 a 49 anos no SIM (ano anterior + mesmo ano) |
| --- | --- | --- | --- |
| GO | 2024 | 167 | 38 |
| TO | 2016 | 89 | 2 |
| AM | 2020 | 37 | 3 |
| BA | 2018 | 39 | 5 |
| TO | 2018 | 27 | 1 |

As duas linhas do Tocantins são do mesmo hospital, incompatível em todos os anos em que registrou óbitos: 222 dos 306 óbitos obstétricos do estado.

O motivo de saída sugere mais de um mecanismo. No hospital de Goiás, 95% dos óbitos do período têm motivo 65 a 67 (óbito da mulher na AIH de parto), códigos vizinhos de 61 a 64, em que a mulher não morreu. No do Tocantins, são 2%, e a troca entre esses códigos não explica o erro.

Nos dois maiores casos, a diferença não se explica por falha no código do estabelecimento no SIM. Um único hospital tem mais óbitos obstétricos no SIH do que o estado inteiro tem de mortes maternas no SIM (causa básica no capítulo O da CID-10, residentes no estado), com ou sem código do estabelecimento: 167 contra 86 em Goiás, em 2024, e 89 contra 19 no Tocantins, em 2016. Nos três outros casos testados (BA 2018, AM 2015 e PR 2016), o total do estado é maior que o do hospital, e o teste não permite concluir.

**A confirmar:** nos demais hospitais, quanto da diferença vem de óbitos no SIM sem o código do estabelecimento, ou com código errado. Essas falhas reduzem a contagem do SIM e pesam mais nos excessos pequenos. Os arquivos mais recentes do SIM podem ser preliminares.

## Por que importa na análise epidemiológica

- O óbito materno é raro (cerca de 40 por 100 mil internações obstétricas, nesta análise). Poucos registros errados alteram taxas: a de 2024 no país é de 45,0 por 100 mil; sem os óbitos do hospital de Goiás, 37,4, próxima da média de 2022, 2023 e 2025 (36,9).
- O erro se concentra em poucos estabelecimentos e cria diferenças falsas entre regiões e saltos falsos em séries históricas.
- Em modelos preditivos, altas normais entram como casos. Se o salto cai no período de teste, as métricas mudam por causa do registro.
- As AIH com óbito indevido tendem a ter poucos procedimentos, o que distorce a comparação do cuidado recebido entre óbitos e altas.

## Como lidar

- Antes de usar `MORTE` como desfecho, comparar com o SIM por `CODESTAB` e ano: os óbitos obstétricos do SIH não deveriam passar do total de mortes de mulheres de 10 a 49 anos. Somar o ano anterior do SIM, porque a competência do SIH pode ser posterior ao óbito ([nota 02](02-competencia-nao-e-internacao.md)).
- Fazer a comparação para todos os estabelecimentos. Procurar só saltos no tempo não encontra o erro contínuo, como o do Tocantins.
- Se a decisão for excluir, retirar o estabelecimento-ano inteiro, com óbitos e altas, definir a regra antes de ver a lista e relatar os resultados com e sem a exclusão.
- O limiar de 3 óbitos acima do SIM é uma escolha, não uma regra da fonte: testar outros (por exemplo, 1 e 5) como análise de sensibilidade.
- Não excluir óbitos só por terem poucos procedimentos: mortes rápidas ou mal registradas têm o mesmo perfil.
- A comparação só encontra os casos impossíveis. Erros espalhados, de um ou dois por hospital, continuam nos dados e devem ser relatados como limitação.

## Fonte

Análise das internações obstétricas do projeto (2015–2025), definidas pelos critérios de Ranzani et al. (2023); conferência nos arquivos do SIM de 2014 a 2025 (DATASUS, `DORES`), em 16/12/2026. Marques et al. (2024) compararam SIH e SIM por estabelecimento de 2012 a 2020, trataram coberturas acima de 100% como provável erro de registro e descreveram falhas do código do estabelecimento no SIM (ver [`../referencias/`](../referencias/)).
