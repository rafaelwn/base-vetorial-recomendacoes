# Especificação de Integração do Qdrant

Este documento descreve a especificação e os passos necessários para integrar o banco de dados vetorial Qdrant ao projeto de sistema de recomendação de e-commerce.

## 1. Objetivo

Atualmente, o processo de recomendação (`recommend` em `modelTrainingWorker.js`) é ineficiente. Para cada usuário, o sistema calcula a pontuação de recomendação para **todos** os produtos existentes, o que não é escalável.

A integração com o Qdrant visa otimizar este processo, permitindo uma busca de similaridade em alta velocidade para encontrar os produtos mais relevantes para um usuário antes de uma etapa de re-ranking.

**Benefícios:**

-   **Performance:** Reduz drasticamente o número de predições que o modelo TensorFlow.js precisa executar.
-   **Escalabilidade:** Permite que o sistema funcione com um número muito maior de produtos e usuários.
-   **Persistência de Vetores:** Armazena os vetores de produtos e usuários, eliminando a necessidade de re-codificá-los a cada sessão.

## 2. Guia de Instalação Local do Qdrant

Para o ambiente de desenvolvimento, usaremos o Docker para executar uma instância do Qdrant localmente.

### Pré-requisitos

-   [Docker](https://docs.docker.com/get-docker/) instalado e em execução na sua máquina.

### Passos para Instalação

1.  **Baixar a Imagem do Qdrant:**
    Abra seu terminal e execute o seguinte comando para baixar a imagem oficial do Qdrant:

    ```bash
    docker pull qdrant/qdrant
    ```

2.  **Iniciar o Contêiner do Qdrant:**
    Execute o comando abaixo para iniciar um contêiner. Isso irá mapear as portas necessárias para a API e a interface web.

    ```bash
    docker run -p 6333:6333 -p 6334:6334 
        -v $(pwd)/qdrant_storage:/qdrant/storage 
        qdrant/qdrant
    ```

    -   `-p 6333:6333`: Mapeia a porta da API REST.
    -   `-p 6334:6334`: Mapeia a porta da API gRPC.
    -   `-v $(pwd)/qdrant_storage:/qdrant/storage`: Cria um volume para persistir os dados do Qdrant no seu diretório atual (em uma nova pasta `qdrant_storage`).

3.  **Verificar se o Qdrant está em Execução:**
    Abra seu navegador e acesse `http://localhost:6333/dashboard`. Você deverá ver a interface web do Qdrant, confirmando que a instância está rodando corretamente.

## 3. Especificação de Implementação

As alterações serão concentradas principalmente no arquivo `src/workers/modelTrainingWorker.js`.

### 3.1. Instalação do Cliente Qdrant

O cliente REST do Qdrant é compatível com o ambiente do navegador/worker.

1.  **Adicionar a dependência ao projeto:**
    ```bash
    npm install @qdrant/js-client-rest
    ```

2.  **Importar o cliente no worker:**
    Adicione o seguinte import no topo de `src/workers/modelTrainingWorker.js`:

    ```javascript
    import { QdrantClient } from '@qdrant/js-client-rest';
    ```

### 3.2. Arquitetura Proposta

1.  **Treinamento do Modelo (`trainModel`):**
    -   Após o `makeContext` criar os vetores de produtos (`productVectors`), estes vetores serão enviados (upsert) para uma coleção no Qdrant chamada `products`.
    -   Os vetores de usuários (`userVectors`) também serão calculados e enviados para uma coleção chamada `users`.

2.  **Geração de Recomendações (`recommend`):**
    -   O vetor do usuário (`userVector`) será usado para fazer uma busca por similaridade na coleção `products` do Qdrant.
    -   Esta busca retornará um número limitado de produtos candidatos (e.g., os 100 mais similares).
    -   O modelo TensorFlow.js (`_model.predict()`) será executado **apenas** sobre esses produtos candidatos para refinar e re-rankear as recomendações.

### 3.3. Etapas de Código

#### 1. Inicializar o Cliente Qdrant

No início do `modelTrainingWorker.js`, inicialize o cliente.

```javascript
// ... outros imports
let _globalCtx = {};
let _model = null;
const qdrantClient = new QdrantClient({ url: 'http://localhost:6333' });
```

#### 2. Modificar a Função `trainModel`

A função `trainModel` será responsável por criar as coleções e popular o Qdrant.

```javascript
async function trainModel({ users }) {
    console.log('Training model with users:', users);
    postMessage({ type: workerEvents.progressUpdate, progress: { progress: 1 } });
    const products = await (await fetch('/data/products.json')).json();

    const context = makeContext(products, users);
    context.productVectors = products.map(product => ({
        name: product.name,
        meta: { ...product },
        vector: encodeProduct(product, context).dataSync()
    }));

    _globalCtx = context;

    // --- Início da Integração com Qdrant ---

    // 1. Criar coleção de produtos
    await qdrantClient.recreateCollection('products', {
        vectors: {
            size: context.dimentions, // Tamanho do vetor do produto
            distance: 'Cosine',
        },
    });

    // 2. Inserir vetores de produtos
    await qdrantClient.upsert('products', {
        wait: true,
        points: context.productVectors.map((item, index) => ({
            id: index, // Usar o índice como ID, ou um ID de produto único
            vector: Array.from(item.vector),
            payload: item.meta,
        })),
    });

    // 3. (Opcional, mas recomendado) Criar e popular coleção de usuários
    const userVectors = users.map(user => ({
        id: user.id,
        vector: Array.from(encodeUser(user, context).dataSync()),
        payload: { name: user.name, age: user.age }
    }));
    await qdrantClient.recreateCollection('users', {
        vectors: {
            size: context.dimentions,
            distance: 'Cosine',
        },
    });
    await qdrantClient.upsert('users', {
        wait: true,
        points: userVectors
    });

    // --- Fim da Integração com Qdrant ---

    const trainData = createTrainingData(context);
    _model = await configureNeuralNetAndTrain(trainData);

    postMessage({ type: workerEvents.progressUpdate, progress: { progress: 100 } });
    postMessage({ type: workerEvents.trainingComplete });
}
```

#### 3. Modificar a Função `recommend`

Esta é a mudança mais crítica, onde a busca no Qdrant substitui a predição em todos os produtos.

```javascript
async function recommend({ user }) {
    if (!_model) return;
    const context = _globalCtx;

    // 1. Codificar o usuário atual para obter seu vetor
    const userVector = encodeUser(user, context).dataSync();

    // 2. Buscar produtos similares no Qdrant
    const searchResult = await qdrantClient.search('products', {
        vector: Array.from(userVector),
        limit: 100, // Buscar os 100 produtos mais próximos
        with_payload: true, // Incluir os metadados do produto
    });

    // 3. Preparar os produtos candidatos para o modelo
    const candidateProducts = searchResult.map(result => ({
        vector: result.vector, // O Qdrant pode retornar o vetor se configurado
        meta: result.payload,
    }));
    
    // Se o Qdrant não retornar o vetor, precisamos codificá-lo novamente
    const candidateVectors = candidateProducts.map(product => {
        // Supondo que `encodeProduct` possa ser chamado com o payload
        return encodeProduct(product.meta, context).dataSync();
    });

    // 4. Criar os pares de entrada (usuário, produto_candidato)
    const inputs = candidateVectors.map(productVector => {
        return [...userVector, ...productVector];
    });
    const inputTensor = tf.tensor2d(inputs);

    // 5. Executar o modelo APENAS nos candidatos
    const predictions = _model.predict(inputTensor);
    const scores = predictions.dataSync();

    // 6. Formatar e ordenar as recomendações
    const recommendations = candidateProducts.map((item, index) => ({
        ...item.meta,
        score: scores[index],
    }));

    const sortedItems = recommendations.sort((a, b) => b.score - a.score);

    // 7. Enviar as recomendações para a UI
    postMessage({
        type: workerEvents.recommend,
        user,
        recommendations: sortedItems.slice(0, 10), // Enviar top 10
    });
}

```

### 3.4. Próximos Passos

1.  Implementar as alterações de código descritas acima no arquivo `src/workers/modelTrainingWorker.js`.
2.  Garantir que o contêiner do Qdrant esteja em execução antes de iniciar a aplicação (`npm start`).
3.  Testar o fluxo de treinamento e recomendação para verificar se a integração está funcionando corretamente.
4.  Ajustar os parâmetros (como o `limit` na busca) para otimizar a qualidade das recomendações.
