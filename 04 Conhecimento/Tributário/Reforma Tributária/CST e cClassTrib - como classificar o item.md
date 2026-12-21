---
tipo: conhecimento
area: Tributário
modulo: Reforma Tributária
temas: [CST IBS CBS, cClassTrib, cesta básica, redução 60%, bonificação, transferência, doação, exportação]
fontes: [NT 2025.002-RTC v1.61 - IBS CBS IS, lcp-214-2025-01-16, tabela cClassTrib v1.71 (Portal NF-e)]
status: revisar
revisar_em: 2026-12-28
vigencia_conferida_em: 2026-12-21 (códigos tirados do curso, tabela v1.71 de 01/09/2026; a tabela não está na base)
certeza: texto expresso para a mecânica (NT); códigos — conferir na tabela oficial vigente
---

# CST e cClassTrib: como classificar o item

> ⚠ **Atualização 21/12/2026 — adiamento para 01/03/2027.** O STF homologou (ad referendum do Plenário) acordo que mantém PIS/COFINS, IPI, IOF-Seguros, ICMS e ISS de 01/01 a 28/02/2027 e leva para **01/03/2027** o início da CBS, das novas alíquotas do IBS e do Imposto Seletivo. As datas de 2027 abaixo valem **a partir de 01/03/2027**, salvo onde indicado. Ver [[Adiamento para 01-03-2027 - acordo homologado no STF (ADI 8053 e 8071)]].

## Em uma frase
O CST (3 dígitos) diz o tipo de tributação; o cClassTrib (6 dígitos) aponta o dispositivo exato da LC 214. Os dois saem da **operação e do produto**, nunca do hábito, e a tabela oficial liga cada código às regras de validação.

## Fundamento
- [[NT 2025.002-RTC v1.61 - IBS CBS IS]] — item 3 (tabela cClassTrib no Portal da NF-e) e regras UB13/UB14.
- [[lcp-214-2025-01-16]] — art. 125 e Anexo I (cesta básica), Anexos VII, VIII e XV.

## Roteiro (5 passos)
1. **Operação**: onerosa? doação? exportação? transferência?
2. **Produto**: NCM **e descrição** estão em algum anexo da LC 214? (NCM parecido não basta.)
3. **Destino/cliente**: governo, ZFM, produtor rural, exterior?
4. **CST** → 5. **cClassTrib**, conferindo se o código aceita o modelo da nota (indNFe/indNFCe — UB14-25).

## Famílias de CST
| CST | Significa | Grupo de valores |
|---|---|---|
| 000 | Tributação integral | sim |
| 200 | Alíquota reduzida, **inclusive a zero** | sim, com gRed |
| 400 / 410 | Isenção / imunidade e não incidência | **não** |
| 510 / 515 | Diferimento | sim, com gDif |
| 550 | Suspensão | sim |
| 620 | Monofásica (combustíveis) | grupo próprio |
| 800 / 810 / 811 | Transferência de crédito e ajustes | grupos próprios (notas de débito/crédito) |
| 220, 221, 222, 830 | Alíquota fixa, base reduzida, exclusão de base | casos específicos |

## Códigos do dia a dia
| cClassTrib | Quando | Redução |
|---|---|---|
| 000001 | Venda tributada sem benefício | 0% |
| 200003 | Cesta básica nacional (Anexo I) | 100% |
| 200014 | Hortícolas, frutas e ovos (Anexo XV) | 100% |
| 200034 / 200035 | Alimentos (Anexo VII) / higiene e limpeza (Anexo VIII) | 60% |
| 200032 / 200009 | Medicamentos: redução parcial / total | 60% / 100% |
| 200047 | Bares e restaurantes | 40% |
| 410001 | Bonificação na própria nota, sem condição | não incide |
| 410002 | Transferência entre estabelecimentos (mesma raiz) | não incide |
| 410003 | Doação ou amostra sem contraprestação (com indDoacao = 1) | não incide |
| 410026 | Doação com anulação de crédito | — |
| 410004 / 550001 | Exportação / exportação de bem com suspensão | imune / suspenso |
| 410999 | Operação não onerosa sem outro enquadramento | não incide |

## Na prática
- **Cesta básica é CST 200, não 400/410**: alíquota reduzida a zero, grupo preenchido com base cheia e alíquota efetiva zero. O vendedor **mantém** os créditos das compras.
- **CST 410 sai sem base e sem valor**: mandar o grupo com zeros também é erro (UB13-20, rejeição 1021).
- **Remessa sem venda** (conserto, demonstração): 410999 se não houver código específico, documentando por que não é onerosa.

## Pontos de atenção
- Os códigos acima vieram do curso (tabela v1.71). **Conferir na tabela vigente** do Portal da NF-e antes de parametrizar cliente; a tabela muda por regulamento.
- cClassTrib é **decisão fiscal documentada** do escritório, não escolha do faturista. Guardar o fundamento por produto.
- Cesta básica já é checada pelo validador (`05 Godois/validador-nfe-rtc/regras_produto.py`).

## Fontes
- Aula: Imersão Documentos Fiscais, Aula 1 (Marla Murillo, 21/12/2026), slides 29 a 31 e casos 2 a 4.

## Relacionadas
- [[Adiamento para 01-03-2027 - acordo homologado no STF (ADI 8053 e 8071)]]
- [[Cálculo do IBS e da CBS na NF-e - base, valor líquido e total]]
- [[NF-e RTC - campos novos, finalidades e referenciamento]]
- [[_Reforma Tributária - mapa do módulo]]
