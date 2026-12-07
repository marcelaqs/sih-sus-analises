# 06. Causa externa no diagnóstico secundário

**Campos:** `DIAG_PRINC`, `DIAG_SECUN`, `DIAGSEC1`

## O que acontece

O tipo de causa externa só passou a ser codificado na AIH em 1998, pela Portaria nº 142/1997; até 1997, a AIH registrava só a natureza da lesão (Portaria de Consolidação GM/MS nº 2/2017, Anexo VII). Em internações por lesões e envenenamentos (capítulo XIX da CID-10), o diagnóstico principal registra a lesão, e a causa externa (capítulo XX, códigos V01 a Y98) vai no primeiro campo de CID secundário. Nos politraumatizados, as demais lesões vão nos outros campos de CID secundário.

O caráter de atendimento também tem códigos para acidentes e lesões (03 a 06), definidos pela Portaria SAS/MS nº 719/2007, art. 4º. Na conferência de arquivos de São Paulo (revisão do omnisus), esses códigos só aparecem com diagnóstico principal S ou T, mas a maioria das AIH com S ou T traz caráter 01 (eletivo) ou 02 (urgência).

## Por que importa na análise epidemiológica

Desfechos ou preditores ligados a violência, acidentes e outras causas externas não aparecem no diagnóstico principal. Buscar só no `DIAG_PRINC` subestima esses casos, o que pesa em estudos sobre violência contra a mulher.

## Como lidar

- Começar séries de causa externa no SIH em 1998.
- Buscar causas externas nos diagnósticos secundários.
- Não usar o caráter de atendimento 03 a 06 como marcador de causa externa: ele deixa de fora a maior parte dos casos.
- O campo onde procurar muda em 2015. De 2008 a 2014, quase todas as AIH com diagnóstico principal S ou T trazem V a Y no `DIAG_SECUN`; desde fev/2015, no `DIAGSEC1` (campos criados pela Portaria SAS/MS nº 1.324/2014, com efeitos a partir de jan/2015). Em 2016 e 2025, o `DIAG_SECUN` não traz mais a causa externa. Jan/2015 não foi medido.
- Só o `DIAGSEC1` foi conferido; não há medida da causa externa nos campos `DIAGSEC2` a `DIAGSEC9`.

## Fonte

Portaria de Consolidação GM/MS nº 2/2017, Anexo VII; Manual Técnico Operacional do SIH; Portaria SAS/MS nº 1.324/2014, art. 3º, § 2º, hoje art. 310, § 2º, da Portaria de Consolidação SAES/MS nº 1/2022 (ver [`../normas/`](../normas/)); conferência em arquivos RD de 2008 a 2025 na revisão do [omnisus](https://github.com/raphaelfh/omnisus).
