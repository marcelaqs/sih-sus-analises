# 03. Códigos que mudam de sentido no tempo

**Campos:** `COBRANCA`, `HOMONIMO`, `ESPEC`

## O que acontece

Algumas tabelas de códigos foram trocadas ao longo dos anos, e o mesmo código passou a significar outra coisa.

| Campo | Períodos |
| --- | --- |
| `COBRANCA` (motivo de saída) | Três tabelas: até 2007 ("Motivo de Cobrança"); 2008 a ago/2010 ("Motivo de Saída/Permanência", Portaria SAS/MS nº 719/2007, art. 5º); desde set/2010. O 51 era óbito sem necropsia até 2007 e passa a ser encerramento administrativo em 2008. Desde set/2010 entram os códigos 61 a 67, só para AIH de parto. |
| `HOMONIMO` | A regra que gera a marca muda em ago/2015: o bloqueio de duplicidade de nomes passa a valer só para AIH sem CNS (Nota Técnica SIHD2 nº 001/2015). A marca cai de 12,9% das AIH (2008 a jul/2015) para 0,7% (ago/2015 a 2026) em Roraima. Os códigos não têm rótulo oficial: os documentos dão 0 (não) e 1 (sim), mas o RD traz sobretudo 0 e 2. |
| `ESPEC` (especialidade do leito) | O 09 era psiquiatria em hospital-dia em 2007; hoje é leito-dia cirúrgico. |

## Por que importa na análise epidemiológica

- Um desfecho ou preditor definido com uma tabela única fica errado para parte dos anos.
- Modelos treinados em um período e aplicados em outro podem estar usando códigos com sentidos diferentes.

## Como lidar

- Decodificar cada campo com a tabela vigente na data da AIH.
- Documentar o período de cada definição de desfecho e preditor.
- Não comparar `HOMONIMO` antes e depois de ago/2015 nem usá-lo como marca de reinternação: ele não diz qual é a outra AIH. O significado dos códigos 1, 2 e 3 foi pedido ao DATASUS pela Lei de Acesso à Informação (dez/2026, **a confirmar**).

## Fonte

Portaria SAS/MS nº 719/2007, arts. 2º e 5º; Nota Técnica SIHD2 nº 001/2015; Manual Técnico Operacional do SIH (2012, p. 11; 2017, pp. 85–86); Manual SIHD2 2009, pp. 89–90; Ipea (2019), p. 136; medidas nos arquivos RD na revisão do [omnisus](https://github.com/raphaelfh/omnisus) (`docs/sources/sih_aih_reduzida.md`).
