---
tipo: conhecimento
area: Tributário
modulo: Reforma Tributária
temas: [Simples Nacional, regime híbrido, IBS CBS por fora do DAS, gTribSN, CRT, tpRegimeIBSCBS, cAtivSN, crédito do adquirente]
fontes: [NT 2026.005-RTC v1.00 - Simples Nacional, NT 2025.002-RTC v1.61 - IBS CBS IS, lcp-214-2025-01-16, lcp-123-2006-12-14]
status: revisar
revisar_em: 2026-12-28
vigencia_conferida_em: 2026-12-21 (base tem a NT 2026.005 v1.00; o curso usa a v1.01 — atualizar)
certeza: texto expresso (leiaute); entendimento predominante (exclusão do ICMS do DAS na base do híbrido ainda sem orientação)
---

# Simples Nacional na NF-e: puro, híbrido e sublimite

> ⚠ **Atualização 21/12/2026 — adiamento para 01/03/2027.** O STF homologou (ad referendum do Plenário) acordo que mantém PIS/COFINS, IPI, IOF-Seguros, ICMS e ISS de 01/01 a 28/02/2027 e leva para **01/03/2027** o início da CBS, das novas alíquotas do IBS e do Imposto Seletivo. As datas de 2027 abaixo valem **a partir de 01/03/2027**, salvo onde indicado. Ver [[Adiamento para 01-03-2027 - acordo homologado no STF (ADI 8053 e 8071)]].

## Em uma frase
No Simples **puro** o IBS/CBS está dentro do DAS: a nota só informa o valor (grupo gTribSN) e não soma ao total. No **híbrido** (opção pelo regime regular do IBS/CBS) a nota calcula como o regime normal e soma ao total, e o cliente se credita do destacado.

## Fundamento
- [[NT 2026.005-RTC v1.00 - Simples Nacional]] — itens 2.1 a 2.3 e evento 412140 (versão vigente: v1.01 — trazer para a base).
- [[NT 2025.002-RTC v1.61 - IBS CBS IS]] — `tpRegimeIBSCBS` (C21a) e `cAtivSN` (I17d).
- [[lcp-214-2025-01-16]] — arts. 41 e 47 (opção pelo regime regular e crédito do adquirente); art. 348, III, c (2026 não se aplica ao Simples).
- Resolução CGSN 140/2018, Anexo I, na redação da Res. CGSN 196/2026 (partilha) — **não está na base**.

## Como preencher
| Situação | CRT | tpRegimeIBSCBS | Grupo no item | Soma ao total? |
|---|---|---|---|---|
| Regime normal | 3 | em branco | gIBSCBS | sim |
| **Simples puro** | 1 | em branco | **gTribSN** | **não** |
| **Simples híbrido** | 1 | **1** | gIBSCBS | sim (IBS e CBS) |
| Excesso de sublimite | 2 | em branco | gTribSN com CBS + gIBSCBS com IBS | só o IBS |
| Opção pelo Simples pendente | 3 | 2, 3 ou 4 | conforme o código | — |
| MEI | 4 | em branco | não informa IBS/CBS do Simples | não |

`cAtivSN`: 01 revenda/industrialização (Anexo I) · 02 demais bens sem ICMS · 03/04 ZFM (Anexo II) · 90 não tributável.

## Exemplo (venda de R$ 5.000, EPP com receita de R$ 600 mil em 12 meses)
| | Puro | Híbrido |
|---|---|---|
| CBS | 1,1022% → R$ 55,11 (gTribSN) | 10,4% → R$ 520,00 |
| IBS | 0,0122% → R$ 0,61 | 0,1% → R$ 5,00 |
| Cliente paga | **R$ 5.000,00** | **R$ 5.525,00** |
| Crédito do cliente (regime regular) | até **R$ 55,72** | **R$ 525,00** |

Percentuais do puro saem da partilha do Anexo I com a receita dos 12 meses — conferir na Res. CGSN vigente.

## Na prática (Godois)
- Decisão **puro x híbrido** é estratégica: cliente do Simples que vende para empresas do regime regular perde competitividade no puro (crédito pequeno). Cliente que vende para consumidor final, em regra, não ganha nada no híbrido. Vale simulação por cliente (tema para análise de regime).
- Datas: NFS-e do Simples desde 01/01/2027; NF-e/NFC-e desde **01/03/2027**.
- NFC-e do Simples: IBS de 0,0090% arredonda a zero em itens pequenos — esperado. Soma do gTribSN é por item; calcular sobre o total pode dar rejeição.
- Evento **412140**: o fisco registra automaticamente a receita e o IBS/CBS do Simples por nota; conferir com a apuração do DAS.

## Pontos de atenção
- No híbrido, a base é simplificada; **como excluir o ICMS pago no DAS da base ainda depende de orientação**.
- Exceções de validação para CRT 1/2 sem tpRegimeIBSCBS (UB13-30 exc. 2; UB56-10 exc. 4).

## Fontes
- Aula: Imersão Documentos Fiscais, Aula 1 (Marla Murillo, 21/12/2026), slides 13, 23 e casos 5 a 7.

## Relacionadas
- [[Adiamento para 01-03-2027 - acordo homologado no STF (ADI 8053 e 8071)]]
- [[Prazos de obrigatoriedade dos documentos fiscais (RTC)]]
- [[Cálculo do IBS e da CBS na NF-e - base, valor líquido e total]]
- [[_Reforma Tributária - mapa do módulo]]
