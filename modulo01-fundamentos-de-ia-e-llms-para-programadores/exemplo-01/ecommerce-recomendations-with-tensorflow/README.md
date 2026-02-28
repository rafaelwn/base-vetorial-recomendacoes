# Sistema de Recomendação para E-commerce com TensorFlow.js

Este projeto é uma aplicação web que demonstra um sistema de recomendação para e-commerce construído com JavaScript e TensorFlow.js. Ele exibe perfis de usuários, listagens de produtos e gera recomendações de produtos com base no histórico de compras do usuário.

## Visão Geral do Projeto

A aplicação permite que os usuários selecionem um perfil, visualizem suas compras passadas e naveguem por uma lista de produtos disponíveis. A principal funcionalidade é a capacidade de treinar um modelo de aprendizado de máquina no navegador para fornecer recomendações de produtos personalizadas.

O projeto é estruturado seguindo uma arquitetura Model-View-Controller (MVC) e utiliza um Web Worker para lidar com o processo de treinamento do modelo sem bloquear a interface principal do usuário.

## Funcionalidades

- **Seleção de Perfil de Usuário**: Escolha de uma lista de usuários para ver seu perfil e histórico de compras.
- **Listagens de Produtos**: Navegue por um catálogo de produtos.
- **Compras Simuladas**: "Compre" produtos para adicioná-los ao histórico de compras do usuário selecionado.
- **Treinamento de Modelo no Navegador**: Treine um modelo de recomendação usando TensorFlow.js diretamente no seu navegador.
- **Recomendações Personalizadas**: Obtenha recomendações de produtos com base no modelo treinado e no histórico de compras.
- **TensorFlow Visor**: Monitore o processo de treinamento do modelo usando o TensorFlow.js Visor.

## Arquitetura

A aplicação é estruturada usando um padrão Model-View-Controller (MVC):

- **`src/`**
  - **`controller/`**: Contém as classes de controller que lidam com a entrada do usuário e mediam entre as views e os services.
    - `ModelTrainingController.js`: Gerencia o processo de treinamento do modelo.
    - `ProductController.js`: Lida com a lógica relacionada a produtos.
    - `TFVisorController.js`: Controla a integração com o TensorFlow Visor.
    - `UserController.js`: Gerencia a funcionalidade relacionada ao usuário.
    - `WorkerController.js`: Lida com a comunicação com o web worker.
  - **`service/`**: Contém as classes de serviço que gerenciam a lógica de negócios e os dados.
    - `ProductService.js`: Busca e gerencia os dados dos produtos.
    - `UserService.js`: Busca e gerencia os dados dos usuários.
  - **`view/`**: Contém as classes de view responsáveis por renderizar a interface do usuário.
    - `ModelTrainingView.js`: Renderiza os controles de treinamento do modelo.
    - `ProductView.js`: Renderiza as listagens de produtos e recomendações.
    - `UserView.js`: Renderiza os perfis de usuário e o histórico de compras.
    - `TFVisorView.js`: Renderiza os controles do TensorFlow Visor.
    - `View.js`: Uma classe base para todas as views.
  - **`workers/`**:
    - `modelTrainingWorker.js`: Um web worker que lida com a tarefa computacionalmente intensiva de treinar o modelo de recomendação em segundo plano.
  - **`events/`**:
    - `events.js`: Um barramento de eventos para comunicação entre diferentes partes da aplicação.

- **`data/`**: Contém os dados JSON para produtos e usuários.
  - `products.json`: Uma lista de todos os produtos disponíveis.
  - `users.json`: Uma lista de usuários e seu histórico de compras inicial.

- **`index.html`**: O arquivo HTML principal da aplicação.
- **`index.js`**: O ponto de entrada da aplicação.

## Como Funciona

1. **Carregamento de Dados**: A aplicação começa carregando os dados de usuário e produto dos arquivos JSON.
2. **Interação do Usuário**: Os usuários podem selecionar um perfil e "comprar" produtos. Essas interações são rastreadas e armazenadas.
3. **Treinamento do Modelo**: Quando o botão "Treinar Modelo" é clicado, a aplicação envia os dados de usuário e produto para o web worker `modelTrainingWorker.js`.
4. **Modelo de Recomendação**: O web worker usa o TensorFlow.js para criar e treinar um modelo de recomendação simples. O modelo aprende a associar usuários aos produtos que eles compraram.
5. **Geração de Recomendações**: Uma vez que o modelo é treinado, ele pode ser usado para prever quais outros produtos um usuário pode se interessar.
6. **Exibição de Recomendações**: Os produtos recomendados são então exibidos na interface do usuário.

## Configuração e Execução

1. **Instale as dependências**:
   ```bash
   npm install
   ```

2. **Inicie a aplicação**:
   ```bash
   npm start
   ```

3. **Abra no seu navegador**:
   Navegue para `http://localhost:8080` para visualizar a aplicação.

## Como Usar

1.  **Selecione um Usuário**: No menu suspenso, escolha um usuário para ver seu perfil.
2.  **Ver Compras Passadas**: A seção "Compras Passadas" mostra os itens que o usuário selecionado comprou.
3.  **Navegar pelos Produtos**: A seção "Produtos" exibe todos os itens disponíveis.
4.  **Simular uma Compra**: Clique no botão "Comprar Agora" em um produto para adicioná-lo ao histórico de compras do usuário atual.
5.  **Treinar o Modelo**: Clique no botão "Treinar Modelo". Você pode monitorar o processo de treinamento usando o TensorFlow Visor, que aparecerá no lado direito da tela.
6.  **Obter Recomendações**: Após o treinamento do modelo, a seção "Recomendações" mostrará produtos que o usuário pode gostar.
