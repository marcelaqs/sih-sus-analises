# 14. Diárias cobradas não são tempo de permanência

**Campos:** `QT_DIARIAS`, `DIAS_PERM`

## O que acontece

`QT_DIARIAS` conta as diárias cobradas. O sistema paga o último dia quando o motivo de saída é permanência, óbito ou transferência, e nesses casos o campo costuma ser `DIAS_PERM` + 1. Em São Paulo, dez/2025:

| Motivo de saída | `QT_DIARIAS` = `DIAS_PERM` + 1 |
| --- | --- |
| Transferência | 88% |
| Óbito | 59% |
| Permanência | 53% |

Na alta e no parto, os dois campos são iguais na maioria das AIH (77% e 99%).

## Por que importa na análise epidemiológica

O tempo de permanência é desfecho e preditor frequente. Usar `QT_DIARIAS` superestima a permanência justamente nos óbitos e nas transferências, o que cria uma associação artificial com o desfecho.

## Como lidar

- Usar `DIAS_PERM` (ou a diferença entre `DT_SAIDA` e `DT_INTER`) para o tempo de permanência.

## Fonte

Manual Técnico Operacional do SIH, 2012, p. 13; conferência em arquivo RD de São Paulo na revisão do [omnisus](https://github.com/raphaelfh/omnisus).
