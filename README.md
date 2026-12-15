# Receitas e Custos — Lissiê

Site estático e interativo para a Giovana salvar receitas e custos da
Confeitaria Lissiê pelo celular, no tempo livre.

- Estrutura centrada em **receitas salvas** (não produtos): opções
  pré-selecionadas das receitas base (massa de chocotone, brigadeiro,
  recheios, brownie, travessas...), nova receita, duplicar e excluir.
  Nenhum custo ou quantidade inventado.
- Cada ingrediente entra pelo **custo proporcional**: quanto usou × preço
  da embalagem ÷ quanto veio nela, com conversão g/kg e ml/L.
- **Sub-receitas reutilizáveis**: uma receita salva entra dentro de outra.
- Mão de obra (horas × valor/hora), custo operacional da cozinha por hora
  conforme intensidade de uso (leve/média/intensa) e embalagem.
- Tudo dividido pelo rendimento → custo por unidade, com sugestões de
  preço de venda de 2× a 3× o custo e margem no preço dela.
- Depois de salva, é só voltar e **modificar o valor** que mudou.
- **Facilidade pra Giovana (14/12):** modelos de 1 toque já montados
  (chocotone de brigadeiro, brownie, travessa Felicidade, docinhos, bolo,
  mini panetone) com ingredientes típicos e unidade/embalagem padrão —
  ela só coloca quanto usou e quanto pagou; ingredientes já usados
  aparecem como botões com o preço lembrado e preço atualizado num lugar
  reflete nas outras receitas; preenchimento guiado em 4 passos com
  exemplos curtos; receitas fechadas em lista (toque pra abrir) e a
  última aberta continua aberta ao voltar.
- Salva automaticamente no navegador (localStorage), com migração dos
  dados da versão anterior (produtos preenchidos viram receitas).
  Sem login, sem backend, sem banco, sem coleta de dados.
- Exportar baixa JSON + CSV; importar lê o JSON (novo ou da versão antiga).
- Paleta C oficial: Creme #F7F0E3, Vinho #6E1A26, Dourado #B08D4A,
  Texto #4A3428.

Publicado em https://luffymonteiro-hub.github.io/lissi--custos/
(GitHub Pages, branch `main`, pasta `/ (root)`).
Responsável: Analista de Custos.
- **Dashboard de indicadores (14/12):** área "📊 Indicadores" dentro do
  próprio site, alimentada só pelos dados preenchidos — receitas com
  custo calculado, custo médio por unidade, margem média vs preço dela,
  alerta de receitas abaixo de 2× o custo, distribuição do custo
  (ingredientes × trabalho × operacional × embalagem, sub-receita
  repartida), receitas mais caras/baratas, ingredientes que mais pesam
  e variação de preço de ingrediente registrada quando ela atualiza um
  preço (histórico local, vai junto no exportar/importar). Gráficos
  leves em CSS, sem biblioteca externa; estado vazio ensina o que
  preencher; vendas/encomendas e faturamento marcados "em breve", sem
  dado inventado.
- **Navegação em subpáginas (15/12):** uma tela por vez pra diminuir o
  scroll — abas Receitas / Eventos / Estoque / Indicadores; em Receitas,
  lista de salvas com busca, tela de modelos de 1 toque e edição guiada
  em 5 passos (Nome → Ingredientes → Dentro → Trabalho → Resultado) com
  Anterior/Próximo, resumo fixo do custo por unidade e salvamento
  automático visível. Fluxo preencher → salvar → analisar: o passo 5 é a
  tela de resultado (custo por unidade, preço sugerido, sobra, mão de
  obra, gás/energia) com próximos passos — Pronto, usar em evento,
  exportar pro Paulo, duplicar.
- **Estoque (15/12):** aba própria pra cadastrar o que já tem
  (ingredientes e produtos prontos, com quantidades; sugestões dos itens
  que ela já usa). Na receita escalada e no orçamento de evento, o site
  compara necessário × estoque e mostra a lista de falta
  (comprar/produzir) e quanto falta produzir do produto pronto. Nada
  inventado: só entra o que ela cadastrar. Salvo no aparelho e vai junto
  no exportar/importar.
- **Concluir pedido com baixa no estoque (15/12):** em cada orçamento
  (evento nomeado e receita escalada "quero produzir X") há o botão
  "Concluir pedido e baixar do estoque", com tela de conferência
  mostrando o que sai do estoque — produto pronto cobre primeiro e o
  restante baixa os ingredientes das receitas necessárias pra produzir.
  Nunca baixa abaixo de zero: o que falta ou não está cadastrado vira
  aviso na conferência. Pedido fica marcado como concluído com data,
  com "Desfazer a baixa" pra restaurar o estoque. Estoque atualizado
  reflete na aba Estoque e nas listas de falta; tudo salvo no aparelho
  e incluído no exportar/importar.
