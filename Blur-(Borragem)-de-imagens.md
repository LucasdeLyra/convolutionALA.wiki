# Para que serve o Blur?
Dentre alguns usos da borragem estão:


* Diminuir o tamanho das imagens, ajudando na compactação
* Diminuir o ruído, pixels mortos, e outras interferências que possam existir
* Uso na fotografia para realçar elementos que o artista achar pertinente


# Blur de Média
O Blur de Média é obtido através da convolução de uma matriz de média dos pixels adjacentes, podendo ser eles todos os que estão ao redor do pixel central, incluindo diagonais e ele mesmo (chamado de Box Blur), ou somente aqueles imediatamente aos seus lados:

 
 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![image](https://user-images.githubusercontent.com/62638872/179389687-b6aab377-dc47-4fc9-b9a7-bcc9cd24e236.png)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![image](https://user-images.githubusercontent.com/62638872/179389674-48aa878e-ea8c-4f8f-8f7b-e0fa736f552c.png)

Uma imagem que passou por 45 iterações do Box Blur:

![rickbox45](https://user-images.githubusercontent.com/62638872/179394009-6c235080-cb25-4550-9c8d-dd22d00102af.jpg)

Agora a mesma imagem, mas que passou por 45 iterações de uma Blur de Média Normal:
![rick_media45](https://user-images.githubusercontent.com/62638872/179394012-360108dd-82b6-4610-8892-6b4d440bae7a.jpg)


Como podemos ver, o Box Blur tende a borrar mais, pelo menos em imagens com muitas cores.
## Margens
Como discutido anteriormente, se não adicionarmos margens às nossas matrizes elas irão diminuir de tamanho a cada iteração. Efeitos de não adicionar bordas, à esquerda a imagem original, à direita uma imagem que foi feita convolução 8 vezes com pouco ou nenhuma margem:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ![A-conventional-AM-halftone-image-the-dot-size-is-exaggerated_Q320](https://user-images.githubusercontent.com/62638872/179393459-9cf67e8d-f0a4-474d-b7ad-500335ca3ae1.jpg)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ![gaussiannoise7](https://user-images.githubusercontent.com/62638872/179393467-5d60ea6b-b462-43d6-9e1c-c978ae7b32af.jpg)


Desta forma, alguns tipos de margens se tornaram populares:

1. Completar com algum valor arbitrário constante, no nosso caso unidimensional o 0 funcionou bem.
2. Duplicar os pixels mais externos de nossa imagem
3. Colar os pixels mais à direita no lado esquerdo da imagem, e vice-versa, esta opção é boa caso queiramos colocar imagens uma ao lado da outra

Um mesmo quadro que passou pelo mesmo filtro de média, mas o de cima utilizando a estratégia "1." enquanto o de baixo a estratégia "2.". Veja como o da baixo se parece mais com o esperado de uma borragem.


![cucuc299](https://user-images.githubusercontent.com/62638872/179433731-85b214f8-b77f-4952-a873-775a7ef80163.jpg)
![aaaaaa299](https://user-images.githubusercontent.com/62638872/179433746-c1c68758-db4a-41eb-82a5-12aead7e165a.jpg)


# Blur de Gauss
Um Blur de Gauss é obtido através da aplicação de um Kernel gerado através de uma função de Gauss.
Uma função de Gauss de duas dimensões é obtida através do produto de duas funções de Gauss, uma em cada dimensão

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![CodeCogsEqn (7)](https://user-images.githubusercontent.com/62638872/179392969-00f6c376-c588-4144-a483-76870f7926e0.gif)

Comparação de uma imagem que pontilhada, à esquerda, com uma que passou pela borragem de Gauss, à direita, podemos ver a eficiência deste tipo de borragem:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ![A-conventional-AM-halftone-image-the-dot-size-is-exaggerated_Q320](https://user-images.githubusercontent.com/62638872/179393459-9cf67e8d-f0a4-474d-b7ad-500335ca3ae1.jpg)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![gaussiannoisenotcroped0](https://user-images.githubusercontent.com/62638872/179393612-6a5c3be3-5539-426f-9660-276362804f3d.jpg)

### Fontes
[Convolução com python](https://medium.com/analytics-vidhya/2d-convolution-using-python-numpy-43442ff5f381)

[Como box-filter funciona](https://stackoverflow.com/questions/36161572/how-does-the-box-filter-look-like-surf-dob)

[Blur de Gauss](https://en.wikipedia.org/wiki/Gaussian_blur)

[Imagem do Rick Astley](https://supersmartphones.plu7.com/2366/aleatorio/gracas-a-rickroll-never-gonna-give-you-up-atinge-recorde-no-youtube/)

[Imagem do ursinho](https://www.researchgate.net/figure/A-conventional-AM-halftone-image-the-dot-size-is-exaggerated_fig3_236121083)



