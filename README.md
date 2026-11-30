# Iguassu Master Clean — Web Catálogo

## Sobre o projeto

O **Web Catálogo da Iguassu Master Clean** é uma aplicação web desenvolvida para apresentar os produtos comercializados pela empresa de maneira organizada e facilitar a consulta ao portfólio.

O sistema reúne uma página inicial institucional e uma página de catálogo. Nesta última, os produtos são carregados a partir de um arquivo JSON e podem ser pesquisados, filtrados por categoria, ordenados alfabeticamente e visualizados em páginas.

## Objetivos

- Organizar a apresentação dos produtos da empresa;
- Facilitar a localização de produtos no catálogo;
- Disponibilizar uma interface adaptável a diferentes tamanhos de tela;
- Facilitar o contato entre clientes e a empresa por meio do WhatsApp.

## Tecnologias e recursos utilizados

| Tecnologia ou ferramenta | Utilização |
|---|---|
| HTML5 | Estruturação das páginas e dos elementos da interface |
| CSS3 | Estilização, layout, animações e adaptação responsiva |
| JavaScript | Interações da interface, busca, filtros, ordenação, paginação e carregamento dos produtos |
| JSON | Armazenamento estruturado das informações dos produtos |
| Visual Studio Code | Ambiente utilizado para edição e desenvolvimento |
| Git e GitHub | Versionamento e hospedagem do código-fonte |
| Todoist | Organização das atividades do projeto |
| Font Awesome 6.5.2 | Ícones utilizados na interface |
| Fonte Orkney | Tipografia local utilizada no projeto |

Ferramentas de inteligência artificial também foram utilizadas como apoio durante etapas de pesquisa, esclarecimento de dúvidas e desenvolvimento.

## Funcionalidades implementadas

- Página inicial com apresentação da empresa e destaques de produtos;
- Página de catálogo com carregamento dinâmico dos produtos a partir de `produtos.json`;
- Pesquisa de produtos pelo nome;
- Histórico local das até cinco pesquisas mais recentes;
- Filtros por categoria: cozinha e utensílios, higiene pessoal e clínica, lavanderia e limpeza geral;
- Opção para visualizar todos os produtos;
- Ordenação alfabética crescente (A–Z) e decrescente (Z–A);
- Seleção de 25 ou 50 produtos por página;
- Paginação dos resultados;
- Menu de navegação adaptado para telas menores;
- Campo de pesquisa responsivo;
- Link de contato com a empresa pelo WhatsApp.

> A descrição detalhada do comportamento dessas funcionalidades está em [docs/funcionalidades.md](docs/funcionalidades.md).

## Estrutura do projeto

A aplicação está organizada em duas páginas HTML e na pasta `resources`, que reúne os estilos, scripts, dados, fontes e imagens.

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
    │       └── [imagens dos produtos]
    └── js/
        └── script.js
```

Para entender a responsabilidade de cada arquivo e diretório, consulte [docs/arquivos.md](docs/arquivos.md).

## Como executar localmente

1. Baixe ou clone o repositório do projeto.
2. Abra a pasta `IMC website` no Visual Studio Code ou em outro editor.
3. Inicie um servidor local na pasta do sistema. No Visual Studio Code, pode ser utilizado um servidor de desenvolvimento, como a extensão Live Server.
4. Acesse `index.html` pelo endereço local disponibilizado pelo servidor.

O uso de um servidor local é recomendado porque o catálogo carrega os dados de `resources/data/produtos.json` por meio da API `fetch`. Abrir o HTML diretamente pelo protocolo `file://` pode impedir essa requisição em alguns navegadores.

A interface também utiliza a folha de estilos do Font Awesome hospedada em CDN; portanto, os ícones dessa biblioteca dependem de conexão com a internet.

## Documentação complementar

- [Arquivos detalhados](docs/arquivos.md) — descreve a estrutura do sistema e a função dos principais arquivos e diretórios.
- [Funcionalidades detalhadas](docs/funcionalidades.md) — explica o comportamento dos recursos disponíveis na aplicação.

## Autoria

- Caio Cesar
- Luiz Felippe
- Pedro Henrique
- Rafael Mezzomo
- Zihara Cyceli
