# Validador de NF-e/NFC-e — Reforma Tributária

Ferramenta da Sexta-Feira para apontar erros em XML de NF-e/NFC-e antes (ou depois) da SEFAZ.

## O que ele confere
1. **Estrutura**: valida o XML contra o schema oficial (pacote PL_010g v1.03), igual à entrada da SEFAZ. Erro aqui = Rejeição 225.
2. **Cálculo**: base × alíquota de IBS estadual, IBS municipal e CBS em cada item; vIBS = UF + Município.
3. **Totais**: soma dos itens × grupo IBSCBSTot (base, IBS UF, IBS Mun, IBS, CBS).
4. **Coerência**: itens sem o grupo IBSCBS; alíquotas diferentes do ano-teste em 2026 (CBS 0,9% e IBS 0,1%) e, em notas normais a partir de 03/2027 (jan–fev/2027 só recebe aviso, pelo acordo homologado no STF), diferentes de IBS 0,05% UF + 0,05% Mun e CBS 10,4% (2027) — sem redução, diferimento ou compra governamental informados (LC 214, arts. 344 e 347; Res. SF 61/2026; NT 2025.002 v1.61).
5. **Cadastro tributário por NCM** (`regras_produto.py`):
   - produto da cesta básica nacional (LC 214, art. 125 e Anexo I) sem CST 200 / cClassTrib 200003;
   - cClassTrib 200003 em NCM que não está no Anexo I;
   - carnes com PIS/COFINS tributado quando a Lei 10.925/2004, art. 1º, XIX, dá alíquota zero.

As camadas 2 a 4 são verificações da Sexta-Feira inspiradas na NT 2025.002-RTC. Não substituem a validação oficial.

## Como usar
- No chat: anexe o XML e peça "valida essa nota". O Claude roda o script e devolve os erros explicados e um painel.
- No computador: `python validar_nfe.py nota.xml schemas/NFe`

## Privacidade
XML de cliente é analisado na hora e **não** é guardado no cofre.

## Próximas melhorias
- Regras oficiais da NT (códigos UB…, VC…) cadastradas uma a uma, com o código de rejeição — lista priorizada em [[Rejeições da NF-e RTC - regras que mais pegam]].
- Grupo do Imposto Seletivo (NT 2026.013, campos em produção em 02/02/2027).
- Coerência CST × cClassTrib pela tabela oficial de classificação tributária.
- Demais anexos de redução da LC 214 (Anexo XV hortícolas, Anexos de redução de 60%) e demais incisos da Lei 10.925.
- Leiaute do Simples Nacional (NT 2026.005) e do split payment (NT 2026.006).
- NFS-e nacional.
