---
tipo: conhecimento
area: Tributário
modulo: Reforma Tributária
temas: [NF-e, NFC-e, leiaute RTC, finNFe, nota de débito, nota de crédito, dPrevEntrega, compra governamental, bem móvel usado, doação, referenciamento]
fontes: [NT 2025.002-RTC v1.61 - IBS CBS IS, lcp-214-2025-01-16]
status: revisar
revisar_em: 2026-12-28
vigencia_conferida_em: 2026-12-21 (NT v1.61 de 12/2026 na base)
certeza: texto expresso (leiaute e regras da NT)
---

# NF-e RTC: campos novos, finalidades e referenciamento

> ⚠ **Atualização 21/12/2026 — adiamento para 01/03/2027.** O STF homologou (ad referendum do Plenário) acordo que mantém PIS/COFINS, IPI, IOF-Seguros, ICMS e ISS de 01/01 a 28/02/2027 e leva para **01/03/2027** o início da CBS, das novas alíquotas do IBS e do Imposto Seletivo. As datas de 2027 abaixo valem **a partir de 01/03/2027**, salvo onde indicado. Ver [[Adiamento para 01-03-2027 - acordo homologado no STF (ADI 8053 e 8071)]].

## Em uma frase
A NF-e ganhou campos para o fisco montar a apuração assistida a partir da nota: duas finalidades novas (crédito e débito), data prevista de entrega, local da operação, compra governamental, bem usado, doação e um grupo IBSCBS por item.

## Fundamento
- [[NT 2025.002-RTC v1.61 - IBS CBS IS]] — grupos B, BB, C, E, I, LC01, UB, VC, VD e W03; regras do capítulo 7.
- [[lcp-214-2025-01-16]] — art. 11 (local da operação), art. 12 (base), arts. 406–407 (bens de capital usados), art. 171 (bem móvel usado de PF).

## Os campos, por pedaço da nota
| Onde | Campo | Para quê |
|---|---|---|
| Identificação | `finNFe` 5 e 6 + `tpNFCredito` / `tpNFDebito` | Notas de crédito e de débito (ver tabela abaixo) |
| Identificação | `dPrevEntrega` (B10a) | Data prevista de entrega: o débito cai no mês certo. Só NF-e normal ou devolução; até 3 meses após a saída; proibido com frete FOB, transporte próprio do destinatário ou sem transporte |
| Identificação | `cMunFGIBS` (B12a) | Município do IBS em venda presencial fora do estabelecimento (indPres 5) sem endereço do cliente |
| Identificação | `cIndOp` (B25d) | Leilão/licitação pública (010104) e mercadoria irregular (010105) |
| Identificação | `gCompraGov` (BB) | Venda a governo: tpEnteGov, pRedutor, tpOperGov, refDFeAnt |
| Emitente | `tpRegimeIBSCBS` (C21a) | Regime do IBS/CBS no Simples (ver nota do Simples) |
| Emitente | `ISUFEmit` (C22) | Inscrição Suframa para alíquota zero da CBS na ZFM/ALC |
| Emitente/Dest. | `gIdentificacaoAdicional` (C23/E21) | CPF + CNPJ adicional |
| Emitente | `gContranotaPR` (C26) | Contranota de produtor rural (tipos 1 a 5) |
| Destinatário | `cCIBObra` (E20) | CNO ou CIB-Obras |
| Item | `indBemMovelUsado` (I17c) | 1 bem móvel usado de PF; 2 venda de bem de capital usado; 3 revenda de bem de capital |
| Item | `identProd` (LC01) | RENAVAM, IMEI (obrigatório no NCM 85171300), nº de série etc. |
| Item | `IBSCBS` (UB12) | CST, cClassTrib, base, alíquotas, valores, reduções |
| Item | `indDoacao` (UB14a) | 1 = doação ou amostra grátis |
| Item | `DFeReferenciado` (VC) | Nota referenciada no item |
| Item | `gPagAntecipado` (VD) | Notas de sinal/antecipação (saiu do cabeçalho na v1.60) |
| Item | `vItem` (VB01) | Total do item com tributos por fora |
| Totais | `IBSCBSTot`, `ISTot`, `vNFTot` | Totais de IBS, CBS, IS e total da nota com tributos por fora |

## Finalidades da nota
| finNFe | Uso |
|---|---|
| 1 Normal | Venda, transferência, remessa, bonificação |
| 2 Complementar | Faltou valor ou quantidade |
| 3 Ajuste | Ajustes de ICMS (o grupo IBSCBS é **proibido** — UB12-05) |
| 4 Devolução | Mercadoria devolvida |
| **5 Crédito** (entrada) | 01 multa e juros · 02 crédito presumido IBS ZFM (só a partir de 2029) · 03 recusa total · 04 redução de valores · 05 sucessão · 06 recusa parcial |
| **6 Débito** (saída) | 01 transferência a cooperativa · 02 anulação de crédito por saída imune/isenta · 03 NF não processada (bloqueado) · 04 multa e juros · 05 sucessão · 06 pagamento antecipado · 07 perda em estoque · 08 desenquadramento SN (bloqueado) · 09 recusa parcial (emitida pelo destinatário) |

"Débito" e "crédito" são sempre do ponto de vista do **emitente**: débito aumenta o tributo que ele deve; crédito reduz.

## Onde referenciar outra nota
| Situação | Onde | Quantas |
|---|---|---|
| Complementar | Cabeçalho (NFref) | uma |
| Devolução | Cabeçalho **ou** item, nunca os dois | uma no cabeçalho; várias no item |
| Crédito 01, 03, 04 | Cabeçalho | uma |
| Crédito 06; débito 04 e 09 | Item (DFeReferenciado) | uma por item |
| Débito 07 (perda em estoque) | Item, com `indRefPerda` (1 IBS/CBS · 2 ICMS · 3 ambos) | várias |
| Entrega após pagamento antecipado | Item (gPagAntecipado) | até 99 |
| Venda de bem usado | Item | uma |

## Exemplo
Nota emitida em 29/01/2027 com entrega prevista para 03/02/2027: informar `dPrevEntrega` = 2027-02-03 (frete CIF). Se a data mudar, o emitente registra o evento **112150** antes do vencimento ([[Eventos do IBS e da CBS na NF-e]]).

## Pontos de atenção
- Data de entrega com frete FOB = rejeição 1157.
- Débito 03 e 08 estão **bloqueados** (B25.1-30, rejeição 1289).
- Bem de capital usado (indBemMovelUsado 2 ou 3) exige `gRedBC`; a redução da base do IBS cai 10% ao ano a partir de 2029 conforme o ano da aquisição.
- Perda em estoque (débito 07) exige `dPerda` a partir de 01/01/2027.

## Fontes
- [[NT 2025.002-RTC v1.61 - IBS CBS IS]].
- Aula: Imersão Documentos Fiscais, Aula 1 (Marla Murillo, 21/12/2026), slides 18 a 27.

## Relacionadas
- [[Adiamento para 01-03-2027 - acordo homologado no STF (ADI 8053 e 8071)]]
- [[Rejeições da NF-e RTC - regras que mais pegam]]
- [[CST e cClassTrib - como classificar o item]]
- [[_Reforma Tributária - mapa do módulo]]
