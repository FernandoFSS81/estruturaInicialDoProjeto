# Estrutura Inicial do Projeto — HTML e CSS

Repositório de estudos de HTML e CSS, com exercícios feitos durante o curso da Origamid. Cada pasta é um exercício independente, com seu próprio `index.html` e `style.css` — dá para abrir e estudar um por vez.

## Como visualizar

Não precisa instalar nada. Basta abrir o arquivo `index.html` da pasta do exercício no navegador (duplo clique no arquivo, ou arraste-o para a janela do navegador).

Para ver o exercício da Bikcraft no celular, diminua a largura da janela do navegador: abaixo de 700px as duas colunas viram uma só.

## Exercícios

| Pasta | O que ensina |
|---|---|
| `background/` | Imagem de fundo (`background-image`, `background-size: cover`, `background-position`) com o título centralizado por cima. |
| `carrosebicicletas/` | Cartões de produto com fundo escuro, destaque em amarelo nos preços e botão de compra. |
| `cinemaorigamid/` | Navegação entre páginas: a página inicial liga para as programações do Rio de Janeiro e de São Paulo, que voltam para o início. |
| `exerciciobikcraft/` | O exercício completo da Bikcraft: cabeçalho com menu, grade de 2 colunas, detalhe vermelho com `::before`, lista de vantagens e rodapé. É o exercício mais completo do repositório. |
| `flexbox/` | Flexbox: itens que dividem a linha (`flex: 1`) e quebram para baixo quando não cabem (`flex-wrap: wrap`). |
| `htmlcss_semanticaorigamid/` | Estilizar por classes (`.titulo`, `.subtitulo`, `.paragrafo`) em vez de estilizar `h1`, `h2` e `p` diretamente. |
| `lista_origamid/` | Os três tipos de lista: sem ordem (`ul`), ordenada (`ol`) e de definição (`dl` com `dt`/`dd`). |
| `navegacao_origamid/` | Menu de navegação: lista sem marcadores virando uma linha horizontal com flexbox. |
| `pontosdereferencia_origamid/` | Landmarks: `nav`, `main` e `article` para leitores de tela encontrarem cada parte da página. |
| `position/` | `position: relative` com `top` e `z-index`: quem fica por cima quando dois elementos se sobrepõem. |
| `pseudoclasses/` | Pseudo-classes `:hover`, `:focus` e `:active`: o link muda de estilo com o mouse, com o teclado (Tab) e durante o clique. |
| `responsivo/` | Design responsivo: grade de 2 colunas no computador que vira 1 coluna no celular, com `@media (max-width: 600px)`. |
| `tipografia/` | Tipografia: fonte, peso, estilo itálico, altura de linha, indentação e espaçamento entre letras. |
| `toprightbottomleft/` | A ordem do relógio em `margin` e `padding`: cima, direita, baixo, esquerda. |
| `unidades/` | `px` (tamanho fixo) versus `rem` (tamanho relativo à fonte do `<html>`). |

## Observações

- Os links com `href="#"` são só exemplos: esses exercícios não têm outras páginas para onde levar.
- A pasta `exerciciobikcraft/` é a versão de exercício da página Bikcraft. Existe um repositório separado só para a Bikcraft (`bikcraft`); as duas versões são independentes.
- As imagens em `img/` (na raiz) não são usadas por nenhum exercício no momento — foram mantidas para uso futuro.
