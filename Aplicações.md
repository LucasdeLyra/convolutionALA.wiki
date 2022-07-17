# Blur de Média
O Blur de Média é obtido através da média dos pixels adjacentes, podendo ser eles todos os que estão ao redor do pixel central, incluindo diagonais e ele mesmo (chamado de Box Blur), ou somente aqueles imediatamente aos seus lados:

 
 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![image](https://user-images.githubusercontent.com/62638872/179389687-b6aab377-dc47-4fc9-b9a7-bcc9cd24e236.png)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![image](https://user-images.githubusercontent.com/62638872/179389674-48aa878e-ea8c-4f8f-8f7b-e0fa736f552c.png)

## Margens
Como discutido anteriormente, se não adicionarmos margens às nossas matrizes elas irão diminuir de tamanho a cada iteração. Efeitos de não adicionar bordas, à esquerda a imagem original, à direita uma imagem que foi feita convolução 8 vezes com pouco ou nenhuma margem:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ![A-conventional-AM-halftone-image-the-dot-size-is-exaggerated_Q320](https://user-images.githubusercontent.com/62638872/179393459-9cf67e8d-f0a4-474d-b7ad-500335ca3ae1.jpg)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ![gaussiannoise7](https://user-images.githubusercontent.com/62638872/179393467-5d60ea6b-b462-43d6-9e1c-c978ae7b32af.jpg)


Desta forma, alguns tipos de margens se tornaram populares:

1. Completar com algum valor arbitrário constante, no nosso caso unidimensional o 0 funcionou bem.
2. Duplicar os pixels mais externos de nossa imagem
3. Colar os pixels mais à direita no lado esquerdo da imagem, e vice-versa, esta opção é boa caso queiramos colocar imagens uma ao lado da outra



# Blur de Gauss
Um Blur de Gauss é obtido através da aplicação de um Kernel obtido através de uma função de Gauss, do tipo:

{\displaystyle G(x,y)={\frac {1}{2\pi \sigma ^{2}}}e^{-{\frac {x^{2}+y^{2}}{2\sigma ^{2}}}}}

Uma função de Gauss de duas dimensões é obtida através do produto de duas funções de Gauss, uma em cada dimensão

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![CodeCogsEqn (7)](https://user-images.githubusercontent.com/62638872/179392969-00f6c376-c588-4144-a483-76870f7926e0.gif)

Comparação de uma imagem que pontilhada, à esquerda, com uma que passou pela borragem de Gauss, à direita:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ![A-conventional-AM-halftone-image-the-dot-size-is-exaggerated_Q320](https://user-images.githubusercontent.com/62638872/179393459-9cf67e8d-f0a4-474d-b7ad-500335ca3ae1.jpg)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![gaussiannoisenotcroped0](https://user-images.githubusercontent.com/62638872/179393612-6a5c3be3-5539-426f-9660-276362804f3d.jpg)

# Detecção de bordas (Edge Detection)



