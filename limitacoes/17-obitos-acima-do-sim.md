# 17. Óbitos maternos no SIH acima do possível pelo SIM

**Campos:** `MORTE`, `COBRANCA`

## O que acontece

Numa análise de mortalidade materna com o SIH, o óbito é a AIH de internação obstétrica com `MORTE` = 1. Nesta nota, chamamos esse registro de **óbito materno hospitalar**. Em alguns hospitais, parte desses óbitos não corresponde, ao que tudo indica, a uma morte.

Para encontrar esses casos, comparamos o SIH com o SIM no mesmo estabelecimento. Um hospital não pode ter, num ano, mais óbitos maternos hospitalares do que mortes de mulheres de 10 a 49 anos, por qualquer causa, que o SIM lhe atribui naquele ano e no anterior.

Nas internações obstétricas de 2015 a 2025, há 4.953 pares de estabelecimento e ano com algum óbito materno hospitalar. Em 72 deles, de 42 estabelecimentos, o SIH passa do SIM em 3 ou mais óbitos. Esses pares somam 861 óbitos maternos hospitalares, 8,4% dos 10.265 do período. Desses, 727 estão acima do máximo possível pelo SIM.

O problema se concentra no Norte e no Centro-Oeste:

| Região | Óbitos maternos hospitalares no SIH | Em estabelecimento-ano incompatível com o SIM | % |
| --- | --- | --- | --- |
| Norte | 1.627 | 354 | 21,8 |
| Centro-Oeste | 1.024 | 186 | 18,2 |
| Nordeste | 3.289 | 199 | 6,1 |
| Sul | 930 | 39 | 4,2 |
| Sudeste | 3.395 | 83 | 2,4 |

Os estabelecimentos aparecem só por UF e ano, sem o código CNES. A comparação mostra que os registros são incompatíveis com o SIM, mas não explica o motivo. Por isso, não cabe apontar hospitais num repositório público.

Os cinco maiores excessos, uma linha por hospital e ano:

| UF | Ano da competência | Óbitos maternos hospitalares no SIH | Mortes de mulheres de 10 a 49 anos no SIM (ano anterior + mesmo ano) |
| --- | --- | --- | --- |
| GO | 2024 | 167 | 38 |
| TO | 2016 | 89 | 2 |
| AM | 2020 | 37 | 3 |
| BA | 2018 | 39 | 5 |
| TO | 2018 | 27 | 1 |

As duas linhas do Tocantins são do mesmo hospital. Ele é incompatível com o SIM em todos os anos em que registrou óbitos e responde por 222 dos 306 óbitos maternos hospitalares do estado.

O motivo de saída sugere mais de um mecanismo. No hospital de Goiás, 95% dos óbitos do período têm motivo 65 a 67 (óbito da mulher na AIH de parto). Os códigos vizinhos, 61 a 64, são de altas em que a mulher não morreu, e uma troca entre eles pode explicar o erro. No hospital do Tocantins, só 2% dos óbitos têm esses motivos, e a troca não explica o erro.

Nos dois maiores casos, a diferença também não vem de falha no código do estabelecimento no SIM. Um único hospital tem mais óbitos maternos hospitalares no SIH do que o estado inteiro tem de mortes maternas no SIM (causa básica no capítulo O da CID-10, residentes no estado), com ou sem código do estabelecimento: 167 contra 86 em Goiás, em 2024, e 89 contra 19 no Tocantins, em 2016. Nos três outros casos testados (BA 2018, AM 2015 e PR 2016), o total do estado é maior que o do hospital, e o teste não permite concluir.

**A confirmar:** nos demais hospitais, quanto da diferença vem de óbitos no SIM sem o código do estabelecimento ou com código errado. Essas falhas reduzem a contagem do SIM e pesam mais nos excessos pequenos. Os arquivos mais recentes do SIM podem ser preliminares.

## Por que importa na análise epidemiológica

- O óbito materno é raro: cerca de 40 por 100 mil internações obstétricas, nesta análise. Poucos registros errados alteram a taxa. A de 2024 no país é de 45,0 por 100 mil; sem os óbitos do hospital de Goiás, cai para 37,4, próxima da média de 2022, 2023 e 2025 (36,9).
- Como o erro se concentra em poucos estabelecimentos, ele cria diferenças falsas entre regiões e saltos falsos nas séries históricas.
- Em modelos preditivos de óbito materno, altas normais entram como casos. Se o salto cai no período de teste, as métricas mudam por causa do registro, não do modelo.
- As AIH com óbito indevido tendem a ter poucos procedimentos. Isso distorce a comparação do cuidado recebido entre mulheres que morreram e mulheres que tiveram alta.

## Como lidar

- Antes de usar `MORTE` como desfecho, comparar com o SIM por `CODESTAB` e ano: os óbitos maternos hospitalares do SIH não deveriam passar do total de mortes de mulheres de 10 a 49 anos. Somar o ano anterior do SIM, porque a competência do SIH pode ser posterior ao óbito ([nota 02](02-competencia-nao-e-internacao.md)).
- Fazer a comparação para todos os estabelecimentos. Procurar só saltos no tempo não encontra o erro contínuo, como o do Tocantins.
- Se a decisão for excluir, retirar o estabelecimento-ano inteiro, com óbitos e altas. Definir a regra antes de ver a lista e relatar os resultados com e sem a exclusão.
- O limiar de 3 óbitos acima do SIM é uma escolha, não uma regra da fonte. Testar outros (por exemplo, 1 e 5) como análise de sensibilidade.
- Não excluir óbitos só por terem poucos procedimentos: mortes rápidas ou mal registradas têm o mesmo perfil.
- A comparação só encontra os casos impossíveis. Erros espalhados, de um ou dois por hospital, continuam nos dados e devem ser relatados como limitação.

## Fonte

Análise das internações obstétricas do projeto (2015–2025), definidas pelos critérios de Ranzani et al. (2023); conferência nos arquivos do SIM de 2014 a 2025 (DATASUS, `DORES`), em 16/12/2026. Marques et al. (2024) compararam SIH e SIM por estabelecimento de 2012 a 2020, trataram coberturas acima de 100% como provável erro de registro e descreveram falhas do código do estabelecimento no SIM (ver [`../referencias/`](../referencias/)).
