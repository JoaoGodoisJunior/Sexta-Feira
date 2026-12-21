---
tipo: conhecimento
area: Tributário
modulo: Reforma Tributária
temas: [obrigatoriedade, DF-e, NF-e, NFS-e, Simples Nacional, cronograma, penalidades]
fontes: [Ato Conjunto RFB/CGIBS 4/2026, Ato Conjunto RFB/CGIBS 7/2026, NT 2025.002-RTC v1.61, lcp-214-2025-01-16]
status: revisar
revisar_em: 2026-12-28
vigencia_conferida_em: 2026-12-21 (somente pelo material do curso; Atos Conjuntos não estão na base)
certeza: entendimento predominante (datas tiradas do curso; conferir nos Atos Conjuntos)
---

# Prazos de obrigatoriedade dos documentos fiscais (RTC)

> ⚠ **Atualização 21/12/2026 — adiamento para 01/03/2027.** O STF homologou (ad referendum do Plenário) acordo que mantém PIS/COFINS, IPI, IOF-Seguros, ICMS e ISS de 01/01 a 28/02/2027 e leva para **01/03/2027** o início da CBS, das novas alíquotas do IBS e do Imposto Seletivo. As datas de 2027 abaixo valem **a partir de 01/03/2027**, salvo onde indicado. Ver [[Adiamento para 01-03-2027 - acordo homologado no STF (ADI 8053 e 8071)]].

## Em uma frase
O regime normal já está obrigado a informar IBS e CBS em quase todos os documentos desde 2026. Em 2027 entram combustíveis, importação e bens imateriais, e o Simples Nacional entra em janeiro (serviço) e em março (mercadoria).

## Já obrigatório em 2026 (regime normal)
| Desde | Documento |
|---|---|
| 03/08/2026 | NF-e, NFC-e, CT-e, CT-e OS, MDF-e, GTV-e, NF3e, DC-e, NFS-e Via, BP-e em geral |
| 01/10/2026 | NFS-e dos serviços em geral da LC 116; NFCom |
| 01/12/2026 | NF-e de IBS/CBS por quem **não é contribuinte do ICMS** (ex.: prestador que vende bem do ativo — NT 2026.007, emissão sem IE pela SVRS) |

## Entra em 2027
> As datas de obrigatoriedade técnica abaixo foram fixadas antes do acordo no STF; aguardar ajuste dos Atos Conjuntos e das NTs para o novo marco de 01/03/2027.

| A partir de | Documento e operação |
|---|---|
| 01/01/2027 | NFS-e de bens imateriais, condomínio, locações e demais serviços; NF-e de combustíveis (monofásico) e de importação; Duimp; NFGas e NFAg; **Simples: NFS-e em geral** |
| 01/03/2027 | NFS-e por plataformas digitais e subitens 1.03, 1.05, 1.09 e 16.01; **Simples: NF-e, NFC-e** e essas NFS-e; BP-e semiurbano, metropolitano e aéreo; NF-e ABI |

## Calendário técnico (para a TI do cliente)
| Produção | O que entra |
|---|---|
| 14/12/2026 | Schema novo da NF-e (débito 09, antecipação no item, valor líquido) |
| 18/01/2027 | Eventos — lote 1 |
| 02/02/2027 | Campos do Imposto Seletivo na NF-e/NFC-e |
| 15/03/2027 | Regras de validação do IS |
| 22/03/2027 | 1º lote de regras da NT 2025.002 v1.61 |
| 05/04/2027 | Eventos — lote 2 |
| 26/04/2027 | 2º lote; vItem e vNFTot obrigatórios (VB01-05, W60-05) |

## Autorizada ≠ correta
- A rejeição por **falta do grupo IBSCBS** (regra UB12-10) segue como "implementação futura" em produção: a nota passa, mas a obrigação legal continua (NT v1.61, detalhamento do cronograma).
- Grupo informado com erro (CST/cClassTrib inexistente, conta que não fecha) **rejeita**.

## Penalidades
- 2026: fase de orientação. Se houver auto de infração por obrigação acessória de IBS/CBS (multas do art. 341-G) sobre fatos de 2026, o contribuinte é intimado a suprir a omissão em **60 dias** — [[lcp-214-2025-01-16]], **art. 348, § 3º** (incluído pela LC 227/2026) · texto expresso.
- 2027: multas por documento ausente ou com erro, além do tributo.

## Na prática (Godois)
- Cliente do regime normal que ainda não destaca IBS/CBS: está atrasado **hoje**.
- Cliente do Simples que vende mercadoria e presta serviço: segue as **duas** datas (janeiro e março).
- Clínicas e prestadores que vendem bem do ativo: NF-e sem IE desde 01/12/2026.

## Pontos de atenção
- Datas tiradas do curso (posição de 20/12/2026). **Conferir nos Atos Conjuntos RFB/CGIBS 4/2026 e 7/2026** antes de passar a cliente.
- Multas de 2027: tabela do art. 341-G e reduções do art. 341-H da LC 214 (ler antes de responder valor de multa).

## Fontes
- Aula: Imersão Documentos Fiscais, Aula 1 (Marla Murillo, 21/12/2026), slides 11 a 16.
- [[NT 2025.002-RTC v1.61 - IBS CBS IS]] — histórico e cronograma.

## Relacionadas
- [[Adiamento para 01-03-2027 - acordo homologado no STF (ADI 8053 e 8071)]]
- [[_Reforma Tributária - mapa do módulo]]
- [[Simples Nacional na NF-e - puro, híbrido e sublimite]]
- [[Eventos do IBS e da CBS na NF-e]]
