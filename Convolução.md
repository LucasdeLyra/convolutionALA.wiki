# Convolução
## O que é?
<br />
 <details>
  <summary>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Formalmente (meh)</summary>
Convolução é uma operação matemática, assim como soma e subtração, entre duas funções que representa quanto o formato de uma impacta no formato da outra. Em Sistema linear invariante no tempo, uma convolução representa o quanto o sinal de input impacta o sinal de output. Comumente a convolução é expressa pelo símbolo de asterisco (*).

Por definição uma convolução entre f e g no tempo t é dada por:

 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ![CodeCogsEqn (1)](https://user-images.githubusercontent.com/62638872/179384396-a0de79ed-9347-4e86-8948-c08b89c74227.gif)

Enquanto sua versão discreta é dada por:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![CodeCogsEqn (2)](https://user-images.githubusercontent.com/62638872/179384464-1e0848b5-1969-4968-943e-ff16ffa00ea3.gif)
 
Algumas das propriedades da convolução são:
Comutatividade: A ordem das funções não altera a convolução 

![CodeCogsEqn (3)](https://user-images.githubusercontent.com/62638872/179387597-c651e1ae-e7fd-4f65-a376-048be4d1432f.gif)

Associatividade: Você escolhe a ordem que fará as convoluções

![CodeCogsEqn (4)](https://user-images.githubusercontent.com/62638872/179387648-ff29d862-c916-4d5d-8152-685d3dde9b5c.gif)

Distributiva sobre a soma: A convolução da soma é a soma das convoluções

![CodeCogsEqn (5)](https://user-images.githubusercontent.com/62638872/179387675-769f33bf-aa2d-407c-a458-290aa501fef2.gif)

</details>
<br /><br />
Informalmente, convolução é a mistura de multiplicação e soma com algumas firulas. Segue uma historinha que irá explicar melhor:

### Ato 1: A ameaça LIg-MA
Suponhamos um mundo completamente hipotético em que uma doença infecciosa chamada LIg-MA, originada no estado de Massachusetts(MA), facilmente tratável, necessita de 2 comprimidos em um dia para seu tratamento completo. Você sendo um profissional da saúde altamente capacitado acaba por ficar responsável por alguns pacientes Ligmados(aqueles que contraíram a doença). Se você souber que hoje existem 69 pessoas a serem tratadas então, logicamente, serão necessários 138 comprimidos para curá-las. Caso amanhã 420 pessoas contraiam LIg-MA então serão necessários 840 comprimidos para tratá-las. (Fácil né?). Tal subida repentina no número de casos alarmou a comunidade acadêmica, contudo...

### Ato 2: SUg-MA contra-ataca
Nesse mundo distópico devido à ingerência dos órgãos estatais, comandadas pela presidenta Beludo, e a incapacidade dos autoridades competentes, o inacreditável aconteceu. No estado do Maranhão(MA), LIg-MA, antes uma doença inofensiva, sofreu mutações no códon 'S' e 'Ug' e agora se tornou uma doença altamente contagiosa e mortal, passando a ser conhecida como SUg-MA.

Nesse cenário alarmante, você, que nunca trocou comprovante de vacina de varíola dos macacos por uma Santana 2.0 amarelo rebaixado, respeita o pronome das pessoas e, assim como Celso Portiolli, nada tem a ver com o atentado de 11 de setembro, é contactado por Cuca, filho da presidenta, para organizar, sem desperdícios e picuinhas o tratamentos dos Sugmados.

Com a maior taxa de mortalidade de SUg-MA, agora o tratamento é trifásico (em três fases), no primeiro dia é necessário tomar três comprimidos, no segundo dois e no terceiro somente um comprimido. Além disso, a maior transmissibilidade do micróbio fez com que em 3 dados dias, você recebesse, respectivamente 80085, 5318008 e 258069758 Sugmados. Seu dever é calcular a quantidade necessária de comprimidos, em cada dia, para dar fim ao SUg-MA. Sabendo que assim que chegam os pacientes começam a ser tratados, quantos dias serão necessários para tratar todos os pacientes? E quantos comprimidos? 
(Afim de não usar números grandes vamos fingir que só temos 4, 5 e 6 pacientes em cada dia, respectivamente)


<details>
  <summary>Dias de tratamento necessários para tratar todos os pacientes</summary>
Serão necessários 5 dias para tratar todos os pacientes pois os pacientes que chegaram no terceiro dia receberão medicamentos no dia 3, 4 e 5
</details>


<details>
  <summary>Como descobrir o total de comprimidos</summary>
1. Colocamos a quantidade de comprimidos necessários e a quantidade de pacientes em dois vetores:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![image](https://user-images.githubusercontent.com/62638872/179387116-62bb3f3c-097f-4739-b3ba-052ff8bac5ae.png)


2. Invertemos um desses vetores:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![image](https://user-images.githubusercontent.com/62638872/179387248-5a3e266a-699c-402e-8ff0-aa210b66f1cb.png)

3. Deslocamos os  vetores de forma que fique claro quanto medicamento será gasto em cada dia:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![image](https://user-images.githubusercontent.com/62638872/179387501-2e81858d-6ab7-42cb-801e-07fef4930442.png)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![image](https://user-images.githubusercontent.com/62638872/179387507-252426fe-0506-4e90-a3f8-aa37f1beca89.png)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![image](https://user-images.githubusercontent.com/62638872/179387524-7f221131-e840-47e2-abcd-f92afc1daf26.png)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![image](https://user-images.githubusercontent.com/62638872/179388049-9afb922b-fb7d-4485-bbf0-1f98855b7bdf.png)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![image](https://user-images.githubusercontent.com/62638872/179387486-280c97c8-b473-4f4c-beac-9b42d3e480f1.png)

4. Perceba que acabamos por gerar um vetor novo, onde cada item representa a quantidade de medicamentos gastos em um dado dia

![image](https://user-images.githubusercontent.com/62638872/179388039-fa571734-5dcc-41e0-9ac3-8cbfc06b68e5.png)


Entendeu? Parabéns, você acaba de inventar a convolução!

</details>

## Convolução em duas dimensões
Vamos recapitular o que é, de fato, uma convolução em uma dimensão:
> escolhemos um vetor para ficar fixo, e outro para percorrê-lo chamamos este de Kernel.
> Fazemos a multiplicação item a item dos valores dos vetores e somamos eles.
> Adicionamos este valor à um novo vetor

O entendimento da convolução com duas dimensões a partir da primeira é simples. De forma semelhante ao caso unidimensional, agora utilizamos um matriz para percorrer as coordenadas de outra, fazendo o produto dos respectivos itens e depois somando seus resultados. Veja que posicionamos o centro de nosso Kernel em uma posição, e é a posição do centro do Kernel que determinará qual posição da matriz resultado será atualizada. Portanto, o tamanho do Kernel, para nós, é sempre ímpar.

![image](https://user-images.githubusercontent.com/62638872/179387901-c72c1d14-c4c1-456f-9893-c7f8283cac33.png)

Perceba que a convolução é muito semelhante ao produto interno mas com matrizes ao invés de vetores. O item de posição 11 é multiplicado com o item de posição 11 do Kernel, o item de posição 12 é multiplicado com o item de posição 12 do Kernel, e assim por diante. Após isso tudo, soma-se todas as parcelas e adicionamos este valor à nossa nova matriz.

![Imagem de um Kernel 3x3 fazendo a convolução de uma matriz 5x5 e retornando uma matriz 3x3](https://user-images.githubusercontent.com/62638872/179387799-ff9417da-bb0f-485a-a1f1-f1839dc9140a.gif)


Veja que ao fazermos essa operação o tamanho da nossa matriz diminuiu. Mas em nosso exemplo unidimensional o tamanho do vetor aumentou. Por quê?

Isso se deve porque, de baixo dos panos, adicionamos alguns valores arbitrários confortáveis na nossa matriz estática:

![image](https://user-images.githubusercontent.com/62638872/179388842-084313de-530e-487c-8e0e-067dfe3dbd5c.png)

Caso queiramos uma matriz de tamanho igual ao original devemos adicionar esses valores arbitrários na "borda" da matriz, chamaremos estes valores de "margem"



## Aplicações
A convolução tem aplicação em áreas como probabilidade, estatística, visão computacional, processamento de imagens, dentre outros...

![image](https://user-images.githubusercontent.com/62638872/179389274-676d6fc3-3ed0-40f5-8494-b93c650df972.png)

### Fontes
https://en.wikipedia.org/wiki/Convolution#:~:text=The%20term%20convolution%20refers%20to,shift%2C%20producing%20the%20convolution%20function.
https://e2eml.school/how_convolutional_neural_networks_work.html
https://betterexplained.com/articles/intuitive-convolution/