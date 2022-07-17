# Convolução
## O que é?
 <details>
  <summary>Formalmente (meh)</summary>
Convolução é uma operação matemática, assim como soma e subtração, entre duas funções que representa quanto o formato de uma impacta no formato da outra. Em Sistema linear invariante no tempo, uma convolução representa o quanto o sinal de input impacta o sinal de output. Comumente a convolução é expressa pelo símbolo de asterisco (*).

Por definição uma convolução entre f e g no tempo t é dada por:

 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ![CodeCogsEqn (1)](https://user-images.githubusercontent.com/62638872/179384396-a0de79ed-9347-4e86-8948-c08b89c74227.gif)

Enquanto sua versão discreta é dada por:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![CodeCogsEqn (2)](https://user-images.githubusercontent.com/62638872/179384464-1e0848b5-1969-4968-943e-ff16ffa00ea3.gif)
  
</details>

Informalmente, convolução é a mistura de multiplicação e soma com algumas firulas. Segue uma historinha que irá explicar melhor:

### Ato 1: A ameaça LIg-MA
Suponhamos um mundo completamente hipotético em que uma doença infecciosa chamada LIg-MA, originada no estado de Massachusetts(MA), facilmente tratável, necessita de 2 comprimidos em um dia para seu tratamento completo. Você sendo um profissional da saúde altamente capacitado acaba por ficar responsável por alguns pacientes Ligmados(aqueles que contraíram a doença). Se você souber que hoje existem 69 pessoas a serem tratadas então, logicamente, serão necessários 138 comprimidos para curá-las. Caso amanhã 420 pessoas contraiam LIg-MA então serão necessários 840 comprimidos para tratá-las. (Fácil né?). Tal subida repentina no número de casos alarmou a comunidade acadêmica, contudo...

### Ato 2: SUg-MA contra-ataca
Nesse mundo distópico devido à ingerência dos órgãos estatais, comandadas pela presidenta Beludo, e a incapacidade dos autoridades competentes, o inacreditável aconteceu. No estado do Maranhão(MA), LIg-MA, antes uma doença inofensiva, sofreu mutações no códon 'S' e 'Ug' e agora se tornou uma doença altamente contagiosa e mortal, passando a ser conhecida como SUg-MA.

Nesse cenário alarmante, você, que nunca trocou comprovante de vacina de varíola dos macacos por uma Santana 2.0 amarelo rebaixado, respeita o pronome das pessoas e, assim como Celso Portiolli, nada tem a ver com o atentado de 11 de setembro, é contactado por Cuca, filho da presidenta, para organizar, sem desperdícios e picuinhas o tratamentos dos Sugmados.

Com a maior taxa de mortalidade de SUg-MA, agora o tratamento é trifásico (em três fases), no primeiro dia é necessário tomar três comprimidos, no segundo dois e no terceiro somente um comprimido. Além disso, a maior transmissibilidade do micróbio fez com que em 3 dados dias, você recebesse, respectivamente 80085, 5318008 e 25806975 Sugmados. Seu dever é calcular a quantidade necessária de comprimidos para dar fim ao SUg-MA. (Afim de não usar números grandes vamos chamar o número de pacientes de n1, n2, n3). Como faz isso?


 