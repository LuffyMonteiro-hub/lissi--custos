# Controle de Custos — Lissiê

Site estático e interativo para a Giovana preencher os custos dos produtos da
Confeitaria Lissiê pelo celular, no tempo livre.

- 30 produtos do Menu de Natal (dez/2026) com preços de venda pré-preenchidos
  (fonte: planilha `controle-custos-lissie-natal.xlsx`). Nenhum custo inventado.
- Campos por produto: preço de venda (editável), ingredientes, embalagem,
  outros e quantidade. Margem em R$ e % calculada na hora.
- Salva automaticamente no navegador (localStorage). Sem login, sem backend,
  sem banco de dados, sem coleta de dados.
- Exportar baixa JSON + CSV; importar lê o JSON exportado.
- Paleta C oficial: Creme #F7F0E3, Vinho #6E1A26, Dourado #B08D4A, Texto #4A3428.

Para publicar no GitHub Pages: Settings → Pages → Branch `main`, pasta `/ (root)`.
