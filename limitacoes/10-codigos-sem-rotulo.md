# 10. Códigos sem rótulo nas tabelas oficiais

**Campos:** `ESPEC`, `COBRANCA`, `GESTOR_COD`, `COD_IDADE`

## O que acontece

Alguns códigos aparecem nos dados, mas não estão nas tabelas de decodificação do DATASUS.

| Campo | Período | Código sem rótulo |
| --- | --- | --- |
| `ESPEC` | desde 2020 | O 17 foi criado pela Portaria SAES/MS nº 245/2020 ("Estabelecimento Exclusivo UTI SUS"), só para AIH de COVID-19 em estabelecimentos com leitos exclusivos de UTI no SUS, mas não está no `LEITOS.CNV`. |
| `COBRANCA` | 1992 a 2007 | O 44 não está no `COBRDETS.CNV`, a tabela da época, que escreve o 54 duas vezes (com e sem necrópsia). |
| `GESTOR_COD` | abr/2006 a 2007 | Os códigos de três caracteres (`000`, `001`, `002` em Roraima, dez/2007): a tabela da época (`AUTORIZ.CNV`) só tem códigos de dois. |
| `COD_IDADE` | todo o período | Nenhum código tem rótulo próprio: as tabelas de idade que o TabWin usa (`IDADEBAS.CNV` e outras, em 1992-2007 e desde 2008) leem três caracteres, a unidade e a idade juntas, e o campo tem um. |

## Por que importa na análise epidemiológica

Códigos sem rótulo viram "ignorado" ou somem em agregações, e um grupo específico de internações (aqui, COVID-19 em UTI exclusiva) fica fora das análises sem que se perceba.

## Como lidar

- Listar os códigos sem rótulo em cada campo antes de modelar.
- Procurar a norma que criou o código.
- Para `COD_IDADE`, ler a unidade junto com `IDADE` (a idade em anos, meses ou dias), em vez de decodificar o campo sozinho.

No omnisus, o 17 recebe desde nov/2026 o rótulo do texto da portaria, e o mapa de `ESPEC` passou a ser mantido à mão. Os casos de `COBRANCA`, `GESTOR_COD` e `COD_IDADE` foram medidos na revisão do omnisus (issues #305 e #306) e o resultado está incorporado desde a versão 0.5.5 (20/12/2026): `COBRANCA` de 1992 a 2007 ganhou o mapa do `COBRDETS.CNV` da época; `GESTOR_COD` ganhou o mapa do `AUTORIZ.CNV` para 1998-2007 e o do `LIBGESTOR.dbf` para 2008 em diante; `COD_IDADE` de 1992 a 2007 continua sem mapa, com o motivo registrado no dicionário.

## Fonte

Portaria SAES/MS nº 245/2020 (ver [`../normas/`](../normas/)); `RD.DEF` e CNV dos pacotes `TAB_SIH` de 1992 a 2007 (FTP do DATASUS, `SIHSUS/200801_/Auxiliar/`); arquivos RD de Roraima da época, conferidos na revisão do [omnisus](https://github.com/raphaelfh/omnisus).
