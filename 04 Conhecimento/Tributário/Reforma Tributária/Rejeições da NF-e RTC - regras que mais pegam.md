---
tipo: conhecimento
area: Tributário
modulo: Reforma Tributária
temas: [rejeição NF-e, regras de validação, UB, IBS CBS, cStat, validador]
fontes: [NT 2025.002-RTC v1.61 - IBS CBS IS]
status: revisar
revisar_em: 2026-12-28
vigencia_conferida_em: 2026-12-21 (NT v1.61 na base)
certeza: texto expresso
---

# Rejeições da NF-e RTC: regras que mais pegam

> ⚠ **Atualização 21/12/2026 — adiamento para 01/03/2027.** O STF homologou (ad referendum do Plenário) acordo que mantém PIS/COFINS, IPI, IOF-Seguros, ICMS e ISS de 01/01 a 28/02/2027 e leva para **01/03/2027** o início da CBS, das novas alíquotas do IBS e do Imposto Seletivo. As datas de 2027 abaixo valem **a partir de 01/03/2027**, salvo onde indicado. Ver [[Adiamento para 01-03-2027 - acordo homologado no STF (ADI 8053 e 8071)]].

## Em uma frase
"A nota foi autorizada" não é teste de qualidade: a falta do grupo IBSCBS ainda passa em produção, mas classificação inexistente, grupo indevido e conta que não fecha já rejeitam. Esta é a cola das regras mais comuns, com o código de rejeição (cStat).

## Fundamento
[[NT 2025.002-RTC v1.61 - IBS CBS IS]], capítulo 7. Códigos de 4 dígitos (≥ 1000) são exclusivos de IBS/CBS/IS.

## Classificação
| Regra | Rejeição | O que dispara |
|---|---|---|
| UB13-10 | 1020 | CST de IBS/CBS inexistente |
| UB14-10 | 1023 | cClassTrib inexistente |
| UB14-20 | 1024 | cClassTrib incompatível com o CST |
| UB14-25 | 1025 | cClassTrib não permitido no modelo (55/65) |
| UB13-20 | 1021 | grupo gIBSCBS informado em CST que não permite (ex.: 410 com zeros) |
| UB13-30 | 1022 | grupo gIBSCBS faltando em CST que exige |
| UB26/45/64-20 | 1033/1074/1079 | CST que exige redução sem o grupo gRed (UF/Mun/CBS) |
| UB27/46/65-10 | 1034/1046/1063 | pRedAliq diferente do previsto para o cClassTrib |
| UB68-10 | 1065 | cClassTrib exige tributação regular (gTribRegular) e não veio |

## Alíquotas
| Regra | Rejeição | Regra de alíquota |
|---|---|---|
| UB18-10 | 1026 | IBS UF: 0,1% em 2026; **0,05% em 2027–2028** |
| UB37-10 | 1036 | IBS Mun: 0% em 2026; **0,05% em 2027–2028** |
| UB56-10 / UB56-20 | 1037 | CBS: 0,9% em 2026; a partir de 2027, a vigente (**10,4%**); zero permitido em ZFM/ALC e com indTransicao408 = 1 |
| UB18-20 / UB37-20 | 1313 / 1314 | compras governamentais 2027–2028 (alíquota do ente comprador concentrada) |

Exceções importantes: devolução, complementar, crédito 01/03/04/06 e débito 04/09 não são checados por alíquota vigente.

## Contas
| Regra | Rejeição | Fórmula |
|---|---|---|
| UB28/47/66-10 | 1035/1047/1064 | pAliqEfet = alíquota × (1 − pRedAliq/100) [× (1 − pRedutor/100) em compra gov.], 4 casas |
| UB35/54/67-10 | 1041/1052/1069 | valor = (vBC − vRedBC) × alíquota (ou pAliqEfet) − vDif − vDevTrib, tolerância 0,01 |
| UB54a-10 | 1150 | vIBS = vIBSUF + vIBSMun (− vCredPres se dedutível) |
| W41/W46/W47/W56-10 | 1080/1084/1085/1091 | totais = soma dos itens |
| W34-10 / W34-20 | 1118 / 1119 | IBSCBSTot sem item com IBS/CBS, ou o contrário |

## Notas de débito, crédito e referência
| Regra | Rejeição | O que dispara |
|---|---|---|
| B25-80 | 1001 | nota de débito/crédito com ICMS, IPI, PIS etc. (salvo exceções: retornos, perda, antecipação) |
| B25-110 / B25-120 | 1161 / 1162 | crédito tem de ser entrada; débito tem de ser saída |
| B25.1-30 | 1289 | débito 03 ou 08 (bloqueados) |
| UB14-70 / UB14-80 | 1200 / 1201 | cClassTrib incompatível com o tipo de débito/crédito |
| VC01-20 | 1010 | referência no cabeçalho **e** no item ao mesmo tempo |
| VC02-14 (VC01-50) | 321 | devolução sem nota referenciada |
| B10a-50 | 1157 | data prevista de entrega com frete FOB/próprio do destinatário/sem transporte |
| UB12-05 | 1307 | grupo IBSCBS em nota de ajuste (finNFe 3) — implementação futura em produção |

## Ainda não rejeitam em produção (implementação futura)
- **UB12-10** (1115): falta do grupo IBSCBS.
- **VB01-05 / W60-05**: vItem e vNFTot obrigatórios — produção em **26/04/2027**.
- Regras de IS (UB01-x, UB05/06/11) — cronograma da NT 2026.013 (15/03/2027).

## Na prática
- O validador da Sexta-Feira (`05 Godois/validador-nfe-rtc/`) cobre schema, cálculo, totais, cesta básica e alíquotas de 2026/2027. As regras por código acima são a lista para ampliar o validador.

## Fontes
- [[NT 2025.002-RTC v1.61 - IBS CBS IS]].
- Aula 2 do curso (22/12/2026) tratará de validações e rejeições — completar.

## Relacionadas
- [[Adiamento para 01-03-2027 - acordo homologado no STF (ADI 8053 e 8071)]]
- [[NF-e RTC - campos novos, finalidades e referenciamento]]
- [[Cálculo do IBS e da CBS na NF-e - base, valor líquido e total]]
- [[_Reforma Tributária - mapa do módulo]]
