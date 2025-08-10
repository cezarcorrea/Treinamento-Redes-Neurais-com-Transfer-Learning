# 🐱🐶 Classificação de Gatos e Cachorros com Transfer Learning

## 📌 Sobre o Projeto

Este projeto demonstra a criação de um modelo de Inteligência Artificial para classificar imagens de cães e gatos. Ele foi desenvolvido no Google Colab utilizando Transfer Learning, uma técnica poderosa que permite treinar modelos de forma rápida e eficiente.

Para isso, utilizei a rede neural VGG16, um modelo pré-treinado no vasto conjunto de dados do ImageNet. As camadas iniciais do VGG16, que já possuem a "habilidade" de reconhecer padrões visuais básicos, foram reutilizadas. Adicionei novas camadas de classificação para adaptar o modelo à tarefa específica de diferenciar gatos e cachorros.


### 🛠 Tecnologias utilizadas

- Python: Versão 3.11.13

- TensorFlow / Keras: Para construção e treinamento do modelo de rede neural.

- Matplotlib: Utilizado para gerar gráficos de desempenho, como a acurácia e a perda (loss) do modelo ao longo do treinamento.

- NumPy: Utilizado para manipulação de arrays numéricos, especialmente no pré-processamento de imagens.

- Google Colab: Plataforma de desenvolvimento em nuvem que oferece acesso a GPUs, acelerando o treinamento do modelo.

### 📂 Estrutura de Pastas

Para que o projeto funcione corretamente, a base de dados de imagens deve seguir a seguinte estrutura no seu Google Drive:

```
MyDrive/
└── meu_projeto_animais/
    ├── testes/
    │   └── foto_teste.png  # Imagens para testar o modelo
    └── dados/
        ├── treinamento/
        │   ├── cachorros/ # Imagens de cachorros para treinar
        │   └── gatos/     # Imagens de gatos para treinar
        └── validacao/
            ├── cachorros/ # Imagens de cachorros para validar o modelo
            └── gatos/     # Imagens de gatos para validar o modelo
```

### 🚀 Como Usar o Projeto

1- Clone o repositório e abra o notebook no Google Colab.

2- Conecte-se ao seu Google Drive para acessar as imagens.

3- Certifique-se de que a estrutura de pastas no seu Drive está correta, conforme o exemplo acima.

4 - Execute as células do notebook para montar o drive, carregar e treinar o modelo e, por fim, testar a previsão com uma nova imagem.


### 📜 Licença
Este projeto está licenciado sob a Licença MIT.

### 📫 Contato

Fique à vontade para visitar meu perfil no GitHub: [@cezarcorrea](https://github.com/cezarcorrea)

---
