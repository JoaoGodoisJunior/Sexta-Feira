---
tipo: conhecimento
area: Tributário
modulo: Reforma Tributária
temas: [eventos NF-e, IBS CBS, apuração assistida, data de entrega, vinculação do pagamento, imobilizado, ZFM, consórcio público, Simples, cancelamento de evento]
fontes: [NT 2026.011 (eventos), NT 2026.006-RTC v1.01 - Vinculação do pagamento, NT 2026.005-RTC v1.00 - Simples Nacional, Ato Conjunto RFB/CGIBS 12/2026]
status: revisar
revisar_em: 2026-12-28
vigencia_conferida_em: 2026-12-21 (NT 2026.011 e Ato Conjunto 12/2026 não estão na base; dados do curso)
certeza: entendimento predominante (conferir na NT 2026.011)
---

# Eventos do IBS e da CBS na NF-e

> ⚠ **Atualização 21/12/2026 — adiamento para 01/03/2027.** O STF homologou (ad referendum do Plenário) acordo que mantém PIS/COFINS, IPI, IOF-Seguros, ICMS e ISS de 01/01 a 28/02/2027 e leva para **01/03/2027** o início da CBS, das novas alíquotas do IBS e do Imposto Seletivo. As datas de 2027 abaixo valem **a partir de 01/03/2027**, salvo onde indicado. Ver [[Adiamento para 01-03-2027 - acordo homologado no STF (ADI 8053 e 8071)]].

## Em uma frase
Nota de débito/crédito é para **valor novo** a lançar (multa, sinal, perda); evento é para quando a nota está certa mas **algo aconteceu depois** (data mudou, bem virou imobilizado, perda no caminho) ou quando a outra parte precisa **aceitar ou recusar**. Para todo evento: quem registra, sobre qual nota e até quando.

## Fundamento
- **NT 2026.011 v1.00** — eventos do IBS e da CBS (os eventos saíram da NT 2025.002 na v1.60). ⚠ Não está na base.
- [[NT 2026.006-RTC v1.01 - Vinculação do pagamento]] — evento 110300 (base em versão anterior à v1.02 do curso).
- [[NT 2026.005-RTC v1.00 - Simples Nacional]] — evento 412140.
- Ato Conjunto RFB/CGIBS 12/2026, arts. 8º, 12 e 208 — prazos dos eventos antigos. ⚠ Não está na base.

## Mapa dos 32 eventos
| Família | Eventos | Quem olha |
|---|---|---|
| Entrega, transporte, sinal e pagamento | 110300, 112130, 112140, 112150, 112160, 211122 | quem vende mercadoria |
| Resposta de quem recebe | 211124, 211128, 211130, 211134 | compras / contas a pagar |
| Pedido e estorno de crédito | 112110, 211110, 211114, 211118, 211140, 211144, 211150, 211154, 211158, 211190 | fiscal e contábil |
| ZFM e áreas de livre comércio | 112120, 112124, 211170, 412150, 412154 | quem opera nessas áreas |
| Governo, Simples e sucessão | 211180, 212110, 212120, 412120, 412130, 412140 | casos específicos |
| Cancelamento de evento | 110001 | autor do evento errado |

## Quando entram
| Lote | Produção | Eventos |
|---|---|---|
| Já disponíveis | — | 112120, 112130, 112140, 112150, 211110, 211124, 211128, 211130, 211140, 211150 e sucessão |
| Lote 1 | 18/01/2027 | 211122, 211134, 412150, 412154 |
| Lote 2 | 05/04/2027 | 112124, 112160, 211114, 211118, 211144, 211154, 211158, 211170, 211180, 211190 |
| Depois | 2028 / 2029 | 112110 (2028); 211170 (2029) |

De 01 a 18/01/2027: controlar à parte devoluções e recusas parciais para registrar depois.

## Os 11 eventos gerais (Aula 1)
| Evento | Quem registra | O que é | Cancela? |
|---|---|---|---|
| **112150** Atualização da data de entrega | emitente | muda a dPrevEntrega e leva o débito ao mês certo; registrar **antes** da data antiga | não; registra outro |
| **110300** Vinculação do pagamento | emitente | liga a nota ao Pix/boleto (preparação do split); informa transação, meio, CNPJ do recebedor e da instituição | sim |
| **211130** Imobilização de item | destinatário | item foi para o imobilizado; define prazo de análise de ressarcimento | sim |
| **112120** Importação na ZFM/ALC sem isenção | importador | parte dos bens não cumpriu as condições | sim |
| **112124** Bem não internalizado na ZFM/ALC | emitente da venda | benefício cai; declara o tributo | sim (um ativo por nota) |
| **211170** IBS na entrada da área incentivada | destinatário | IBS com 70% da alíquota normal (só a partir de 2029) | sim |
| **412150** Chegada na área incentivada | fisco AC/AM/AP/RO/RR | marco para cobrar o IBS na entrada | só o fisco |
| **412154** Desembaraço concluído | fisco AC/AM/AP/RO/RR | fim do desembaraço | só o fisco |
| **211180** Compra por consórcio público | consórcio | percentual de cada ente | não; registra outro |
| **412140** Tributação do Simples | fisco (automático) | receita e IBS/CBS do Simples por nota | — |
| **110001** Cancelamento de evento | autor do evento | desfaz evento que admite cancelamento | — |

## Eventos antigos que pesam mais (Ato Conjunto 12/2026, segundo o curso)
| Evento | Quem | Prazo | Por que importa |
|---|---|---|---|
| Cancelamento 110111 | emitente | 24 h a partir de 2028 | depois, só nota de crédito |
| Ciência 210210 | destinatário | 10 dias | só diz que viu |
| Confirmação 210200 | destinatário | 90 dias | impede nota de crédito por cancelamento |
| Operação não realizada 210240 | destinatário | 90 dias | apoia a recusa total |
| Desconhecimento 210220 | destinatário | 90 dias | protege contra uso do CNPJ |
| Insucesso na entrega 110192 | emitente | — | registra que a carga não foi entregue |

## Na prática (Godois)
- Orientar clientes: **confirmar a operação (210200) só depois de conferir a carga** — a confirmação trava a nota de crédito por cancelamento.
- Rotina de compras dos clientes do regime regular passa a incluir aceites e eventos: sem eles o crédito pode não aparecer na apuração assistida.

## Pontos de atenção
- Eventos ligados a débito/crédito (sinal, perda, aceite, estorno — 21 eventos) são tema da Aula 2 (22/12/2026): completar esta nota.
- Trazer a NT 2026.011 e o Ato Conjunto 12/2026 para a base e conferir códigos e prazos.

## Fontes
- Aula: Imersão Documentos Fiscais, Aula 1 (Marla Murillo, 21/12/2026), slides 55 a 69.

## Relacionadas
- [[Adiamento para 01-03-2027 - acordo homologado no STF (ADI 8053 e 8071)]]
- [[NF-e RTC - campos novos, finalidades e referenciamento]]
- [[Prazos de obrigatoriedade dos documentos fiscais (RTC)]]
- [[_Reforma Tributária - mapa do módulo]]
