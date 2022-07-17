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


![gx](https://user-images.githubusercontent.com/62638872/179423418-c97c50cb-199c-4860-b061-5290edfe6f94.jpg)
![gy](https://user-images.githubusercontent.com/62638872/179423421-0e3832a0-d1be-4a69-952c-e3a35f541b97.jpg)

Após obter as componente verticais e horizontais, aplicamos a seguinte fórmula para determinar a intensidade(quão perto do branco) do novo pixel:

![CodeCogsEqn (9)](https://user-images.githubusercontent.com/62638872/179422357-25ca9b01-50ec-48cc-80a7-966b6a2d4fe8.gif)

Seria essa a norma do vetor?[🤔](https://emojipedia.org/thinking-face/)

Por fim, a imagem original e o contorno obtido como resultado da convolução de Prewitt


![FWYljkhWIAALcAX](https://user-images.githubusercontent.com/62638872/179423409-bbb6576a-4a78-4bb4-81e4-30701cf6777c.jpg)
![PREWITT1](https://user-images.githubusercontent.com/62638872/179423410-43e5f868-dd33-44ee-96f7-4b63761f8fb8.jpg)


## Operador de Sobel
Os operadores de Sobel são obtidos através das derivadas discretas em relação ao pixel central do Kernel. Desta forma, ao contrário do operador de Prewitt, o operador de Sobel discrimina pela proximidade ao píxel central, dando mais valor aos pixels adjacentes. Os operadores de Sobel são:

![CodeCogsEqn (10)](https://user-images.githubusercontent.com/62638872/179422495-50cce631-0e89-45db-b631-62db310ab6ad.gif)


Comparando a mesma imagem obtida através da convolução de operadores de Sobel, à esquerda, com os obtidos com operadores de Prewitt, à direita:

![sobel](https://user-images.githubusercontent.com/62638872/179423379-05ff02e4-6f8b-4b8e-bc04-99d344f96c8c.jpg)
![PREWITT1](https://user-images.githubusercontent.com/62638872/179423382-5d24398e-c071-4d23-bda4-bf574b2aae10.jpg)


### Fontes

[Operador de Sobel](https://en.wikipedia.org/wiki/Sobel_operator)

[Explicação de Sobel](https://nrsyed.com/2018/02/18/edge-detection-in-images-how-to-derive-the-sobel-operator/)

[Operador de Prewitt](https://en.wikipedia.org/wiki/Prewitt_operator)

[Gradiente de Image](https://en.wikipedia.org/wiki/Image_gradient)

[Derivadas Parciais](https://en.wikipedia.org/wiki/Partial_derivative)

[Diferenças Finitas](https://en.wikipedia.org/wiki/Finite_difference)

[Quociente da Diferença](https://en.wikipedia.org/wiki/Difference_quotient)









