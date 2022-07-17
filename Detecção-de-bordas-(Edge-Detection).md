# Detecção de bordas (Edge Detection)
Edge Detection é o nome dado às técnicas de processamento de imagem que visam delimitar objetos numa imagem.
A detecção de bordas é comumente usada para facilitar a utilização de inteligências artificiais (IAs) e outros modelos de machine learning, já que deixa mais claro para as máquinas os padrões de formato de objetos. As técnicas mais comum de detecção de bordas medem as mudanças repentinas de intensidade luminosa, quão mais próximo de branco ou preto um pixel está, muitas vezes determinando um gradiente. A maioria delas funciona melhor com imagens em escala de cinza, visto que a diminuição de um canal de cor RGB não necessariamente indica menor luminosidade.

## Gradiente de Imagem
Um gradiente de uma imagem nada mais é do que quanto, em que direção e sentido, está havendo a mudança de cor ou intensidade na imagem. Ou seja, um gradiente de uma imagem bidimensional nada mais é do que um vetor 2D, contendo a derivada discreta de seus componentes verticais e horizontais. Gradientes são um dos blocos fundamentais da visão computacional. Para obter tais gradientes é comum utilizar-se duas convoluções, uma para achar a derivada vertical e outra para achar a derivada horizontal.

![image](https://user-images.githubusercontent.com/62638872/179418477-b43db9fc-fea4-434a-abac-b7853d3e7a69.png)


## Operador de Prewitt
Como dito anteriormente, a maior parte das técnicas de detecção de bordas utilizam-se de gradientes com as derivadas discretas para poder identificar as margens de um objeto. Os Operadores de Prewitt são matrizes quadradas, como devem ser nossos Kernels, os operadores de Prewitt não discriminam por proximidade do pixel a ser alterado. Os dois operadores de Prewitt são:

![CodeCogsEqn (8)](https://user-images.githubusercontent.com/62638872/179422300-e4e1f153-cd86-4bff-a8e4-17bce60b4484.gif)

Aplicando convolução com estes dois vetores sobre uma imagem temos: 

![gx](https://user-images.githubusercontent.com/62638872/179422334-3141bfb1-7678-4539-8860-b2d5c12d25ae.jpg)
![gy](https://user-images.githubusercontent.com/62638872/179422336-29cbfb00-3a31-4d23-bd6c-0a228f80fc85.jpg)

Após obter as componente verticais e horizontais, aplicamos a seguinte fórmula para determinar a intensidade(quão perto do branco) do novo pixel:

![CodeCogsEqn (9)](https://user-images.githubusercontent.com/62638872/179422357-25ca9b01-50ec-48cc-80a7-966b6a2d4fe8.gif)

Seria essa a norma do vetor?[🤔](https://emojipedia.org/thinking-face/)

Por fim, a imagem original e o contorno obtido como resultado da convolução de Prewitt

![PREWITT1](https://user-images.githubusercontent.com/62638872/179422388-716702f6-9a4a-4582-ad75-9605ffcaaa95.jpg)
![FWYljkhWIAALcAX](https://user-images.githubusercontent.com/62638872/179422382-14682cd6-f637-4c42-b319-86b5eb0ea3de.jpg)

## Operador de Sobel
Os operadores de Sobel são obtidos através das derivadas discretas em relação ao pixel central do Kernel. Desta forma, ao contrário do operador de Prewitt, o operador de Sobel discrimina pela proximidade ao píxel central, dando mais valor aos pixels adjacentes. Os operadores de Sobel são:

![CodeCogsEqn (10)](https://user-images.githubusercontent.com/62638872/179422495-50cce631-0e89-45db-b631-62db310ab6ad.gif)


Comparando a mesma imagem obtida através da convolução de operadores de Sobel, à esquerda, com os obtidos com operadores de Prewitt, à direita:

![sobel](https://user-images.githubusercontent.com/62638872/179422529-6ac5e5c0-8f11-486c-8166-2beaf5b061dd.jpg)
![PREWITT1](https://user-images.githubusercontent.com/62638872/179422533-38d3a307-1172-4b1d-84d1-c7a7568359fe.jpg)

### Fontes
https://en.wikipedia.org/wiki/Difference_quotient
https://en.wikipedia.org/wiki/Recurrence_relation#difference_operator
https://en.wikipedia.org/wiki/Roberts_cross
https://en.wikipedia.org/wiki/Sobel_operator
https://en.wikipedia.org/wiki/Prewitt_operator
https://en.wikipedia.org/wiki/Image_gradient
https://en.wikipedia.org/wiki/Partial_derivative
https://en.wikipedia.org/wiki/Finite_difference