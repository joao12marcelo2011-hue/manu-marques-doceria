# Manu Marques Doceria — Site Oficial (v3 Polida)

Site responsivo e otimizado para mobile da **Manu Marques Doceria** (`@manumarques_doceria`, Jardim Atlântico, Olinda - PE).

## Melhorias aplicadas na v3

- Header mobile em linha única (sem quebra de título) com botão compacto de sacola e contador animado.
- Filtros de categoria em trilho horizontal deslizável no mobile.
- KPIs de história (`5,0★`, `53 avaliações`, `2021`) em grade compacta de 3 colunas no mobile.
- Barra fixa de orçamento no rodapé (aparece só quando há itens selecionados) e ocultação inteligente do botão flutuante do WhatsApp para não cobrir botões nem o formulário.
- Todos os botões WhatsApp reaproveitam automaticamente os modelos selecionados e os dados preenchidos no formulário.
- Lightbox com navegação Anterior/Próxima, teclado (`Esc`, `←`, `→`) e botão direto para selecionar o modelo.
- SEO (`og:*` e JSON-LD `Bakery`), acessibilidade (`focus-visible`, `aria-selected`, `prefers-reduced-motion`) e `overflow-x: clip`.

## Como publicar no GitHub Pages

1. Envie `index.html`, `.nojekyll` e a pasta `assets/` para a raiz de um repositório público no GitHub.
2. Acesse **Settings → Pages**.
3. Em **Source**, selecione `Deploy from a branch`, branch `main` e pasta `/ (root)`, e clique em **Save**.
