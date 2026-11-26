# Bikcraft

Site institucional da Bikcraft, uma marca fictícia de bicicletas elétricas. O projeto apresenta os modelos, opções de seguro e canais de contato em páginas estáticas feitas com HTML e CSS.

**Demonstração:** [fernandaselva.github.io/bikcraft](https://fernandaselva.github.io/bikcraft/)

## Prévia do site

![Captura de tela da página inicial da Bikcraft](https://image.thum.io/get/width/1200/crop/800/https://fernandaselva.github.io/bikcraft/)

## Páginas e funcionalidades

- **Início** (`index.html`): apresentação da marca, modelos em destaque, recursos das bicicletas, depoimento, parceiros e planos de seguro.
- **Bicicletas** (`bicicletas.html`): catálogo dos modelos Nimbus Stark, Magic Might e Nebula Cosmic.
- **Detalhes dos modelos** (`bicicletas/`): páginas individuais com informações e ficha técnica de cada bicicleta.
- **Seguros** (`seguros.html`): planos Prata e Ouro, vantagens e perguntas frequentes.
- **Contato** (`contato.html`): formulário, dados de contato e endereços das lojas.
- **Orçamento** (`orcamento.html`): formulário para escolher uma bicicleta ou plano e informar dados pessoais e de entrega.
- **Termos e condições** (`termos.html`): página com as condições do projeto.

O site também inclui navegação entre páginas, links de telefone e e-mail e apresentação adaptável a diferentes tamanhos de tela. Os formulários estão presentes na interface; o repositório não inclui um serviço de servidor para processar os envios.

## Tecnologias

- HTML5
- CSS3
- Google Fonts: Merriweather, Poppins e Roboto

As páginas são estáticas e não dependem de ferramentas de compilação ou pacotes adicionais.

## Como executar localmente

1. Baixe ou clone este repositório.
2. Abra a pasta do projeto no terminal.
3. Inicie um servidor local simples:

   ```bash
   python -m http.server 8000
   ```

4. Acesse [http://localhost:8000](http://localhost:8000) no navegador.

Também é possível abrir o arquivo `index.html` diretamente no navegador, mas o servidor local ajuda a manter o mesmo tipo de navegação entre páginas usado em um site publicado.

## Estrutura principal

- `index.html` e demais arquivos HTML: páginas do site.
- `bicicletas/`: páginas de detalhes dos modelos.
- `css/`: estilos gerais e estilos organizados por página e componente.
- `img/`: imagens, ícones e logotipo.
