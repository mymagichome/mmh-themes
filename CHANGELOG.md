# Changelog

## 0.2.1
Versão estável da 0.2.1-beta.1.
- **Seletores legíveis.** As listas de opções abriam com fundo transparente e o texto se misturava com
  a tela de trás. `card-background-color` passa a ser grafite sólido (`#2B2622`) nos dois temas.
- Item selecionado nas listas em azul MMH (`#34454A`).
- O vidro dos cards não muda. Menu lateral, tabelas de dados e emblemas continuam transparentes.

## 0.2.1-beta.1
- **Seletores legíveis.** As listas de opções abriam com fundo transparente e o texto se misturava com
  a tela de trás. `card-background-color` passa a ser grafite sólido (`#2B2622`) nos dois temas.
- Item selecionado nas listas em azul MMH (`#34454A`).
- O vidro dos cards não muda. Menu lateral, tabelas de dados e emblemas continuam transparentes.

## 0.2.0
- **Sem card-mod.** O vidro dos cards usa as variáveis nativas do HA (`ha-card-background:
  var(--mmh-vidro)` e `ha-card-backdrop-filter`); títulos e markdown só de texto ficam sem vidro pelo
  próprio HA. Os fundos responsivos (desktop/tablet/celular) e o logo passam a ser aplicados pelos
  **MMH Cards 0.37.3+**.
- Lite: mesmo vidro, sem desfoque.

## 0.1.1
- Logo do topo só em telas a partir de 870 px (no celular não aparece). Com o
  MMH Cards 0.21+, o logo é feito pelos cards e configurado em "Cores da casa".

## 0.1.0
- Primeira versão: temas `mmh-premium` (vidro com desfoque) e
  `mmh-premium-lite` (sem desfoque, para tablets de parede).
- Paleta do marketing (Direção estética 2026): azul #5A868C para ações e
  ligado, azul-claro #C3D8D9 para informação, âmbar #CB9564 só para luz,
  grafite quente no vidro, off-white no texto, fonte Outfit.
- Tokens `mmh-*` lidos pelos MMH Cards e cores nativas do HA (switches,
  sliders, diálogos, menus, estados) no mesmo padrão.
- Fundos responsivos (`fundo00..03` em desktop/tablet/mobile) e logo no
  topo, nos mesmos caminhos do `magic-home-premium`.
