# Funcionalidades do sistema

Este documento descreve o comportamento das funcionalidades identificadas no código-fonte do **Web Catálogo da Iguassu Master Clean**.

## 1. Navegação

A navegação principal é apresentada no cabeçalho das páginas e permite alternar entre **Início** e **Produtos**.

- **Indicação da página atual:** o item correspondente à página aberta recebe uma classe visual de seleção.
- **Logo:** funciona como elemento de identidade visual e, na página de produtos, direciona para a página inicial.
- **Menu para telas menores:** o botão de menu abre uma navegação lateral com os mesmos destinos principais. O fundo recebe uma camada visual de destaque enquanto o menu está aberto.
- **Contato:** o botão “Fale conosco” direciona para uma conversa com a empresa pelo WhatsApp.

## 2. Pesquisa de produtos

A pesquisa está disponível no cabeçalho e em uma interface adaptada para dispositivos menores.

- **Pesquisa pelo nome:** o termo informado é comparado ao nome dos produtos. A busca não considera o texto da descrição.
- **Ação de pesquisa:** pode ser iniciada pelo botão de pesquisa ou pela tecla `Enter`.
- **Pesquisa na página inicial:** quando realizada em `index.html`, o usuário é encaminhado para `produtos.html`, e o termo é enviado pelo parâmetro `busca` da URL.
- **Resultados no catálogo:** na página de produtos, o catálogo é atualizado para apresentar os itens cujo nome contém o termo pesquisado.
- **Histórico de pesquisas:** os termos são armazenados no `localStorage` do navegador. O sistema mantém até cinco pesquisas recentes, organizadas da mais recente para a mais antiga.
- **Reutilização de pesquisa:** os itens do histórico podem ser selecionados para repetir uma pesquisa.
- **Limpeza da pesquisa:** o controle de remoção da busca limpa o termo aplicado e retorna o catálogo para a categoria “Todos”.

A pesquisa é feita sem diferenciar letras maiúsculas e minúsculas e remove espaços excedentes no início e no fim do termo.

## 3. Filtros por categoria

Na página de produtos, os filtros permitem restringir os resultados a uma categoria. As opções identificadas no código são:

| Categoria exibida | Valor utilizado no JSON |
|---|---|
| Cozinha e utensílios | `cozinha` |
| Higiene pessoal e clínica | `higiene` |
| Lavanderia | `lavanderia` |
| Limpeza geral | `limpeza` |
| Todos | `todos` |

Os produtos são classificados por meio do campo `valor` presente em cada objeto de `produtos.json`.

Como os filtros são opções de seleção única, somente uma categoria pode ficar ativa por vez. Ao selecionar uma categoria, o sistema limpa o termo de pesquisa dos campos, reinicia a paginação e atualiza os produtos exibidos.

A opção **Todos** remove a restrição por categoria e permite visualizar os produtos de todas as categorias.

## 4. Ordenação alfabética

O catálogo disponibiliza duas opções de ordenação:

- **A–Z:** organiza os produtos em ordem alfabética crescente;
- **Z–A:** organiza os produtos em ordem alfabética decrescente.

A ordenação considera o campo `nome` de cada produto. Ao alterar a opção, a página atual é reiniciada para que os resultados sejam apresentados desde o início da nova ordenação.

## 5. Quantidade de produtos e paginação

O usuário pode escolher quantos produtos deseja visualizar por página:

- **25 produtos**;
- **50 produtos**.

Depois de aplicar a busca e o filtro, o sistema calcula a quantidade de páginas necessária para os resultados. Os botões de paginação são criados de acordo com esse total.

Ao selecionar outra página, o catálogo apresenta apenas os produtos correspondentes àquela faixa de resultados. Quando há apenas uma página de resultados, os controles de paginação ficam ocultos.

A quantidade de produtos por página é aplicada depois da pesquisa, do filtro e da ordenação.

## 6. Cards de produtos

Os cards são construídos dinamicamente pelo JavaScript com base nos objetos encontrados em `resources/data/produtos.json`.

Cada card apresenta:

- Imagem do produto;
- Nome;
- Descrição;
- Botão com o texto “Adquira já”.

O caminho da imagem é obtido do campo `imagem` do respectivo objeto JSON. O nome e a descrição também são obtidos dos dados cadastrados.

## 7. Responsividade

A interface possui regras de estilo para se adaptar a diferentes dimensões de tela.

- **Desktop:** apresenta a navegação principal, os controles de pesquisa e a estrutura do catálogo em uma disposição adequada a telas maiores.
- **Telas menores:** utiliza o menu lateral e a interface de pesquisa móvel.
- **Catálogo:** os cards e os demais elementos visuais são reorganizados conforme o espaço disponível.

As adaptações visuais são definidas principalmente em `resources/css/style.css`, por meio de media queries e recursos de layout como Flexbox e Grid.

## 8. Interações visuais

O sistema utiliza recursos visuais para indicar estados e responder às ações do usuário, incluindo:

- **Hover:** alterações visuais em elementos interativos quando o cursor passa sobre eles;
- **Seleção:** indicação dos itens ativos, como a página atual e as opções de ordenação;
- **Transições e animações:** efeitos aplicados a determinados elementos da interface, incluindo a abertura e o fechamento de componentes móveis;
- **Efeito de revelação:** o JavaScript utiliza `IntersectionObserver` para adicionar a classe `visible` a elementos `.reveal-card` da seção de produtos da página inicial quando entram na área visível da tela.

---

Voltar para a [Página inicial](../README.md).
