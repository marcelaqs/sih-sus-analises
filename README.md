# sih-sus-analises

Limitações do SIH/SUS para análises epidemiológicas: campos, códigos e normas.

O Sistema de Informações Hospitalares (SIH/SUS) é uma base de faturamento. Vários campos registram o que foi cobrado, não o que aconteceu com a paciente, e alguns códigos mudaram de sentido ao longo dos anos. Isso gera erros silenciosos em análises epidemiológicas: indicadores que mudam por causa de uma regra e não da realidade, variáveis que parecem informativas, mas medem outra coisa, e, em modelos preditivos, vazamento de informação entre treino e teste.

Este repositório reúne essas limitações, com a fonte oficial de cada uma, como base para análises epidemiológicas com o SIH (indicadores, séries históricas, estudos de associação e modelos preditivos), incluindo o artigo sobre o uso do SIH em predição no SUS.

**Status:** em construção (atualizado em dez/2026).

## Conteúdo

| Pasta | O que tem |
| --- | --- |
| [`limitacoes/`](limitacoes/) | Uma nota por limitação: campo, período, por que importa na análise epidemiológica, como lidar e fonte |
| [`normas/`](normas/) | Portarias e notas técnicas citadas, com link oficial e SHA-256 da cópia local |
| [`referencias/`](referencias/) | Manuais, leiautes, dicionários e fontes secundárias |

## Limitações

| Nº | Limitação | Campos |
| --- | --- | --- |
| 01 | [AIH não é pessoa](limitacoes/01-aih-nao-e-pessoa.md) | `N_AIH`, `IDENT` |
| 02 | [Competência não é data de internação](limitacoes/02-competencia-nao-e-internacao.md) | `ANO_CMPT`, `MES_CMPT`, `DT_INTER`, `DT_SAIDA` |
| 03 | [Códigos que mudam de sentido no tempo](limitacoes/03-codigos-mudam-no-tempo.md) | `COBRANCA`, `HOMONIMO`, `ESPEC`, `CAR_INT`, `GESTOR_COD` |
| 04 | [Óbito materno fora dos motivos 41 a 43](limitacoes/04-obito-materno-motivos.md) | `COBRANCA`, `MORTE` |
| 05 | ["Ignorado" que não é ignorado](limitacoes/05-ignorado-falso.md) | `ETNIA`, `RACA_COR`, `SEXO` |
| 06 | [Causa externa no diagnóstico secundário](limitacoes/06-causa-externa.md) | `DIAG_PRINC`, `DIAG_SECUN`, `DIAGSEC1` |
| 07 | [Campos de UTI medem disponibilidade](limitacoes/07-uti-disponibilidade.md) | `UTI_MES_TO`, `MARCA_UTI` |
| 08 | [Procedimento realizado é o faturado](limitacoes/08-procedimento-faturado.md) | `PROC_REA` |
| 09 | [Campos sempre vazios em internações obstétricas](limitacoes/09-campos-vazios-obstetricia.md) | `VAL_SANGUE`, `VAL_UCI`, `INFEHOSP`, `GESTRISCO`, `NUM_FILHOS` |
| 10 | [Códigos sem rótulo nas tabelas oficiais](limitacoes/10-codigos-sem-rotulo.md) | `ESPEC`, `COBRANCA`, `GESTOR_COD`, `COD_IDADE` |
| 11 | [Causa do óbito não está no SIH](limitacoes/11-causa-do-obito.md) | `CID_MORTE`, `CID_ASSO` |
| 12 | [Raça/cor muda de regra no tempo](limitacoes/12-raca-cor-no-tempo.md) | `RACA_COR` |
| 13 | [Diárias de acompanhante não mostram a presença do acompanhante](limitacoes/13-diarias-acompanhante.md) | `DIAR_ACOM` |
| 14 | [Diárias cobradas não são tempo de permanência](limitacoes/14-diarias-nao-sao-permanencia.md) | `QT_DIARIAS`, `DIAS_PERM` |
| 15 | [Diagnóstico sem crítica de compatibilidade com o procedimento](limitacoes/15-diagnostico-sem-critica.md) | `DIAG_PRINC`, `PROC_REA` |
| 16 | [Tabela de procedimentos muda em 2008](limitacoes/16-tabela-procedimentos-2008.md) | `PROC_REA`, `PROC_SOLIC` |
| 17 | [Óbitos maternos no SIH acima do possível pelo SIM](limitacoes/17-obitos-acima-do-sim.md) | `MORTE`, `COBRANCA` |

## Relação com o omnisus

Parte destas limitações foi identificada na revisão do dicionário do SIH no [omnisus](https://github.com/raphaelfh/omnisus), feita com a Letícia. As correções do dicionário entraram no omnisus por pull request (PRs #240 a #244 e #284, nov/2026), com conferência do Raphael; aqui ficam as consequências para as análises epidemiológicas. As notas 03, 06, 10, 12 e 14 foram atualizadas em dez/2026 com o que ele corrigiu ou mediu. O que a revisão mediu nos arquivos de 1992 a 2007 (issues #305 e #306) está incorporado no omnisus desde a versão 0.5.5, de 20/12/2026.

## Autoria

Marcela Quaresma Soares, LABDAPS, Faculdade de Saúde Pública da USP.

> O presente trabalho faz parte do projeto de pós-doutorado de Marcela Quaresma Soares e foi realizado com apoio da Fundação de Amparo à Pesquisa do Estado de São Paulo (FAPESP), Brasil. Processo nº 2024/07552-3.

## Licença

Textos e tabelas: [CC BY 4.0](LICENSE). Documentos oficiais em `normas/` são públicos.
