# Arquivos e estrutura do projeto

Este documento descreve a organização do sistema **Web Catálogo da Iguassu Master Clean** e a responsabilidade dos principais arquivos e diretórios.

## Estrutura do projeto

```text
IMC website/
├── index.html
├── produtos.html
└── resources/
    ├── css/
    │   └── style.css
    ├── data/
    │   └── produtos.json
    ├── fonts/
    │   ├── orkney-bold.otf
    │   ├── orkney-light.otf
    │   ├── orkney-medium.otf
    │   ├── orkney-regular.otf
    │   └── SIL Open Font License.txt
    ├── img/
    │   ├── Iguaçu logo.png
    │   └── produtos/
    │       └── imagens dos produtos
    └── js/
        └── script.js
```

## Páginas HTML

### `index.html`

É a página inicial do sistema. Apresenta a identidade visual da Iguassu Master Clean, os elementos de navegação e uma área de destaque para produtos.

A página contém:

- **Cabeçalho (`header`):** reúne a logo, a navegação principal, a pesquisa, o acesso ao contato pelo WhatsApp e o menu utilizado em telas menores.
- **Conteúdo principal (`main`):** apresenta o conteúdo de introdução e a área de produtos em destaque.
- **Rodapé (`footer`):** reserva uma área para informações complementares da empresa e formas de contato.

A pesquisa disponível na página inicial encaminha o usuário para `produtos.html`, levando o termo informado pela URL por meio do parâmetro `busca`.

### `produtos.html`

É a página que apresenta o catálogo de produtos. Sua estrutura inclui:

- **Cabeçalho:** mantém a navegação e os recursos de pesquisa e contato.
- **Caminho de navegação (`breadcrumb`):** indica que o usuário está na página de produtos.
- **Área de controles (`hero`):** apresenta o título do catálogo, os controles de ordenação, a quantidade de produtos por página e a indicação de pesquisas aplicadas.
- **Área de filtros (`filtros`):** permite selecionar uma categoria ou a opção para visualizar todos os produtos.
- **Área de resultados (`produtos`):** recebe os cards gerados dinamicamente e os controles de paginação.
- **Rodapé:** reserva espaço para informações complementares.

## Arquivos CSS

### `resources/css/style.css`

Concentra as regras de apresentação visual das páginas. Define, entre outros aspectos:

- Cores e identidade visual;
- Tipografia e tamanhos de texto;
- Espaçamentos, dimensões e posicionamento;
- Aparência de menus, botões, campos e cards;
- Estados visuais de seleção e interação;
- Animações e transições;
- Adaptações para diferentes larguras de tela, utilizando recursos como Flexbox, Grid e media queries.

## Arquivos JavaScript

### `resources/js/script.js`

Controla os comportamentos dinâmicos da aplicação. Entre suas responsabilidades estão:

- Buscar o arquivo JSON que contém os dados dos produtos;
- Criar os cards do catálogo a partir dos dados recebidos;
- Pesquisar produtos pelo nome;
- Registrar e recuperar o histórico de pesquisas;
- Aplicar o filtro de categoria;
- Ordenar os produtos alfabeticamente;
- Definir a quantidade de produtos exibidos por página;
- Gerar os botões de paginação;
- Controlar a abertura e o fechamento do menu e da pesquisa em telas menores;
- Atualizar elementos visuais de navegação e acompanhar a exibição de elementos da página inicial.

O script utiliza `fetch` e `async/await` para carregar os dados de forma assíncrona. Também utiliza `localStorage` para manter o histórico de pesquisas no navegador.

## Dados dos produtos

### `resources/data/produtos.json`

Armazena os dados utilizados para montar os cards do catálogo. Cada produto é representado por um objeto JSON com os seguintes campos:

| Campo | Descrição |
|---|---|
| `id` | Identificador do produto no conjunto de dados |
| `nome` | Nome apresentado no card e utilizado na pesquisa e na ordenação |
| `descricao` | Texto descritivo apresentado no card |
| `imagem` | Caminho da imagem correspondente ao produto |
| `valor` | Código da categoria utilizada pelo filtro |

O campo `valor` utiliza os códigos `cozinha`, `higiene`, `lavanderia` e `limpeza`, que correspondem às opções de categoria presentes na página do catálogo.

Os dados são carregados pelo JavaScript. Assim, a inclusão ou alteração de produtos no catálogo é feita atualizando esse arquivo e mantendo os campos esperados pelo script.

## Recursos visuais

### `resources/fonts/`

Armazena os arquivos da família tipográfica Orkney utilizados na interface, incluindo variações de peso. O diretório também contém o arquivo `SIL Open Font License.txt`, relacionado à licença da fonte.

### `resources/img/`

Armazena os recursos gráficos do sistema.

- `Iguaçu logo.png`: imagem da identidade visual utilizada no cabeçalho.
- `produtos/`: diretório com as imagens associadas aos produtos cadastrados em `produtos.json`.

## Dependências externas

A aplicação referencia a biblioteca **Font Awesome 6.5.2** por meio de uma CDN para disponibilizar ícones. O acesso a essa folha de estilos depende de conexão com a internet.

---

Voltar para a [Página inicial](../README.md).
