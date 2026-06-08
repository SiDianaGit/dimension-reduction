# Processamento de Imagens do Zero (RGB ➔ Tons de Cinza ➔ Binarização)

Este repositório contém uma implementação em Python puro para a conversão de imagens coloridas (RGB) em matrizes de tons de cinza (0 a 255) e, subsequentemente, em imagens binarizadas (0 e 255 - preto e branco). 

O principal diferencial deste projeto é que **toda a lógica matemática de manipulação de pixels foi desenvolvida do zero**, sem a utilização de bibliotecas prontas de visão computacional (como OpenCV ou Scikit-Image). O código foi projetado especificamente para ser executado no **Google Colab**.

---

## 🚀 Objetivo do Projeto

Demonstrar a mecânica fundamental por trás do processamento digital de imagens. Ao converter uma imagem colorida para tons de cinza e depois binarizá-la, criamos um ambiente de alto contraste que serve como etapa primária para algoritmos de **identificação de bordas** e extração de características em pipelines de Visão Computacional.

---

## 🧮 Fundamentos Matemáticos Utilizados

### 1. Conversão para Tons de Cinza (Luminância)
Em vez de apenas tirar a média aritmética dos canais R, G e B, o algoritmo utiliza a fórmula de **Luminância Relativa**, que pondera os canais de acordo com a percepção de sensibilidade do olho humano (que é mais sensível ao verde e menos ao azul):

$$\text{Cinza} = 0.299 \times R + 0.587 \times G + 0.114 \times B$$

### 2. Binarização (Limiarização / Thresholding)
A binarização avalia cada pixel da matriz em tons de cinza contra um valor de corte estipulado ($\text{limiar}$). pixels que possuem intensidade igual ou superior ao limiar tornam-se brancos, e os demais pretos:

$$f(x, y) = \begin{cases} 255, & \text{se } \text{Cinza}(x, y) \ge \text{limiar} \\ 0, & \text{caso contrário} \end{cases}$$

---

## 🛠️ Tecnologias e Dependências

Para garantir o foco na lógica algorítmica purista, foram utilizadas apenas bibliotecas básicas para suporte de infraestrutura (entrada, saída e estruturas de dados matriciais):

* **NumPy**: Apenas para armazenamento das imagens em formato de matrizes (`arrays`).
* **Pillow (PIL)**: Utilizada estritamente para abrir o arquivo carregado e convertê-lo em uma matriz RGB inicial.
* **Matplotlib**: Para renderização das imagens finais lado a lado.
* **google.colab.files**: Para habilitar o upload de arquivos direto do seu computador para o ambiente de nuvem do Colab.

---

## 📋 Como Executar no Google Colab

1. Acesse o [Google Colab](https://colab.research.google.com/).
2. Crie um novo Notebook.
3. Copie o código completo contido no arquivo principal deste repositório e cole em uma célula de código.
4. Execute a célula (`Shift + Enter`).
5. Um botão de **"Escolher arquivos"** aparecerá. Selecione qualquer imagem colorida (`.jpg`, `.jpeg` ou `.png`) do seu computador.
6. Aguarde o processamento. O algoritmo exibirá o resultado com as três imagens alinhadas: a original colorida, a versão em níveis de cinza e o resultado binarizado pronto para análise de bordas.

---

## 🧬 Estrutura das Funções Principais

O código é modularizado em funções puras:

```python
def converter_para_cinza(imagem_matriz):
    # Processa a matriz tridimensional (Altura x Largura x 3) 
    # e retorna uma matriz bidimensional (Altura x Largura) em níveis de cinza.
    ...

def binarizar_imagem(img_cinza, limiar=127):
    # Avalia a matriz bidimensional pixel a pixel contra o limiar 
    # e retorna a imagem em preto e branco absoluto (0 ou 255).
    ...
