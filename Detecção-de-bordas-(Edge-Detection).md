# Detecção de bordas (Edge Detection)
Edge Detection é o nome dado às técnicas de processamento de imagem que visam delimitar objetos numa imagem.
A detecção de bordas é comumente usada para facilitar a utilização de inteligências artificiais (IAs) e outros modelos de machine learning, já que deixa mais claro para as máquinas os padrões de formato de objetos. As técnicas mais comum de detecção de bordas medem as mudanças repentinas de intensidade luminosa, quão mais próximo de branco ou preto um pixel está, muitas vezes determinando um gradiente. A maioria delas funciona melhor com imagens em escala de cinza, visto que a diminuição de um canal de cor RGB não necessariamente indica menor luminosidade.

## Gradiente de Imagem
Um gradiente de uma imagem nada mais é do que quanto, em que direção e sentido, está havendo a mudança de cor ou intensidade na imagem. Ou seja, um gradiente de uma imagem bidimensional nada mais é do que um vetor 2D, contendo a derivada discreta de seus componentes verticais e horizontais. Gradientes são um dos blocos fundamentais da visão computacional. Para obter tais gradientes é comum utilizar-se duas convoluções, uma para achar a derivada vertical e outra para achar a derivada horizontal.

![image](https://user-images.githubusercontent.com/62638872/179418477-b43db9fc-fea4-434a-abac-b7853d3e7a69.png)


## Operador de Prewitt
Como dito anteriormente, a maior parte das técnicas de detecção de bordas utilizam-se de gradientes com as derivadas discretas para poder identificar as margens de um objeto. Os Operadores de Prewitt são matrizes quadradas, como devem ser nossos Kernels, com 3 vetores que determinam a primeira derivada discreta de um conjunto de pixels. Os dois operadores de Prewitt são:




### Fontes
https://en.wikipedia.org/wiki/Difference_quotient
https://en.wikipedia.org/wiki/Recurrence_relation#difference_operator
https://en.wikipedia.org/wiki/Roberts_cross
https://en.wikipedia.org/wiki/Sobel_operator
https://en.wikipedia.org/wiki/Prewitt_operator
https://en.wikipedia.org/wiki/Image_gradient
https://en.wikipedia.org/wiki/Partial_derivative
https://en.wikipedia.org/wiki/Finite_difference