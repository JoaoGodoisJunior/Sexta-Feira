---
tipo: conhecimento
area: Tributário
modulo: Reforma Tributária
temas: [base de cálculo IBS CBS, cálculo por fora, valor líquido, vProd, vItem, vNFTot, ICMS na base, alíquota reduzida]
fontes: [lcp-214-2025-01-16, NT 2025.002-RTC v1.61 - IBS CBS IS, NT 2026.008-RTC v1.00 - Valor líquido do produto]
status: revisar
revisar_em: 2026-12-28
vigencia_conferida_em: 2026-12-21 (LC 214 de 28/08/2026 e NT v1.61 na base)
certeza: texto expresso (base, art. 12); controvertido (IBS/CBS na base do ICMS)
---

# Cálculo do IBS e da CBS na NF-e: base, valor líquido e total

> ⚠ **Atualização 21/12/2026 — adiamento para 01/03/2027.** O STF homologou (ad referendum do Plenário) acordo que mantém PIS/COFINS, IPI, IOF-Seguros, ICMS e ISS de 01/01 a 28/02/2027 e leva para **01/03/2027** o início da CBS, das novas alíquotas do IBS e do Imposto Seletivo. As datas de 2027 abaixo valem **a partir de 01/03/2027**, salvo onde indicado. Ver [[Adiamento para 01-03-2027 - acordo homologado no STF (ADI 8053 e 8071)]].

## Em uma frase
IBS e CBS são calculados **por fora**, sobre o valor da operação **sem** ICMS, ISS, PIS, COFINS, IPI e sem eles mesmos; o Imposto Seletivo, ao contrário, **entra** na base. Na nota: preço líquido → vProd (com ICMS) → vItem e vNFTot (com IBS, CBS e IS).

## Fundamento
- [[lcp-214-2025-01-16]], **art. 12** (texto expresso):
  - § 1º — entra o valor integral cobrado: juros, multas, encargos, **descontos condicionados**, frete cobrado na operação, **tributos incidentes** (o IS, portanto) e demais importâncias.
  - § 2º — não entram: o próprio IBS/CBS (I), o **IPI** (II), **descontos incondicionais** que constem da nota (III e § 3º), reembolsos por conta e ordem (IV), **ICMS, ISS, PIS e COFINS de 2026 a 2032** (V).
- [[NT 2025.002-RTC v1.61 - IBS CBS IS]] — fórmulas: vIBSUF/vIBSMun/vCBS = (vBC − vRedBC) × alíquota (ou pAliqEfet) − vDif − vDevTrib (UB35-10, UB54-10, UB67-10); pAliqEfet = alíquota × (1 − pRedAliq) × (1 − pRedutor) (UB28-10); tolerância de R$ 0,01.
- [[NT 2026.008-RTC v1.00 - Valor líquido do produto]] — valor líquido do produto (base ainda na v1.00; curso usa a v1.02).

## Cadeia de valores do item
1. **vProdLiq** — preço sem nenhum tributo (ponto de partida).
2. **vProd** — com o ICMS dentro; **sem** CBS, IBS e IS.
3. **vItem** — vProd − desconto + frete/seguro/outros + IPI + ST… (+ CBS, IBS e IS por fora).
4. **vNFTot** — soma dos vItem: o que o cliente paga. Obrigatórios a partir de 26/04/2027 (VB01-05, W60-05).

## Exemplo numérico (R$ 1.000 líquidos, ICMS 17%, 2027, tributação integral)
| Passo | Conta | Valor |
|---|---|---|
| Base IBS/CBS | preço líquido | 1.000,00 |
| CBS | 1.000 × 10,4% | 104,00 |
| IBS | 0,50 (UF) + 0,50 (Mun) | 1,00 |
| Total da nota | (1.000 + 104 + 1) ÷ 0,83 | 1.331,33 |
| ICMS | 1.331,33 × 17% | 226,33 |
| vProd | 1.000 + 226,33 | 1.226,33 |
| Prova | 1.226,33 + 104 + 1 | 1.331,33 |

**Com alíquota reduzida de 60%** (ex.: Anexo VII, cClassTrib 200034): CBS 4,16% e IBS 0,02% + 0,02% → R$ 41,60 + R$ 0,40 = **R$ 42,00** por R$ 1.000 (em vez de R$ 105,00). A base continua cheia; o desconto é no percentual.

**Com Imposto Seletivo** (refrigerante, IS 2,6%): IS 26,00 → base IBS/CBS 1.026,00 → CBS 106,70 → IBS 1,02 → total antes do ICMS 1.133,72.

## Controvérsia: IBS e CBS entram na base do ICMS?
| Leitura | Total da nota | ICMS |
|---|---|---|
| **Com inclusão** (entendimento divulgado por PR, SP, ES, MG, PE e RS para 2027, segundo o curso) | 1.331,33 | 226,33 |
| **Sem inclusão** (ICMS só sobre preço + ICMS: 1.000 ÷ 0,83) | 1.309,82 | 204,82 |

Diferença de **R$ 21,51 por R$ 1.000 líquidos**. A LC 214 trata da base do IBS/CBS, não da base do ICMS: a questão é da LC 87/1996 (art. 13) e da legislação de cada estado. Discussão judicial e no PLP 16/2025. **Grau: controvertido.** Para cliente do RS, conferir o ato da SEFAZ-RS que fundamenta a inclusão antes de parametrizar e guardar o fundamento.

## Pontos de atenção
- Sistema que coloca CBS/IBS **dentro** do vProd conta o tributo duas vezes no total.
- Arredondamento por item, duas casas; o total soma os itens arredondados (NFC-e: calcular sobre o total dá diferença de centavos e rejeita).
- Contrato, pedido e boleto precisam dizer se o preço é com ou sem CBS/IBS.
- Desconto condicionado (depende de evento futuro) **não** reduz a base.

## Para refletir
- Se o IBS/CBS é "por fora" e não integra a própria base, faz sentido ele integrar a base do ICMS no período de convivência? Qual leitura respeita melhor a não cumulatividade e a transparência pretendidas pela EC 132?

## Fontes
- Aula: Imersão Documentos Fiscais, Aula 1 (Marla Murillo, 21/12/2026), slides 7, 32 a 37 e 43; casos 1 e 2.

## Relacionadas
- [[Adiamento para 01-03-2027 - acordo homologado no STF (ADI 8053 e 8071)]]
- [[Transição 2026-2033 e alíquotas de 2027]]
- [[CST e cClassTrib - como classificar o item]]
- [[Imposto Seletivo - regime de 2027]]
- [[_Reforma Tributária - mapa do módulo]]
