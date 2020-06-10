## Leitura do LDR instável

### Descrição do problema
O primeiro problema foi conseguir fazer os LDRs terem uma leitura que fizesse algum sentido, pois os valores oscilavam muito para uma diferença de cor entre preto e branco desprezível.
### Solução
O que foi feito para minimizar os problemas foi prender ambos o LED e o LDR próximos um do outro, e dentro de uma cápsula que só permitia que o LDR recebesse informações de um furo apontado para o chão, de forma a identificar com mais precisão quando estava passando por uma superfície branca ou preta.

***

## Erros na confecção da placa PCB
### Descrição do problema
Outro problema foi relacionado com a confecção da placa PCB. Por conta de falta de experiência, a placa foi feita com alguns problemas fundamentais, de forma a ter que refazer o projeto: As trilhas estavam pequenas demais, e a distância delas não era satisfatória. Além disso, o plano de ground não foi conectado ao terra, o que fez com que só fosse gasto tinta no papel fotográfico usado na placa, pois na prática ele não serviu pra nada.
### Solução
Por isso, antes de fazer um projeto de PCB, é interessante sempre começar revisando as regras no software, e as alterando conforme as necessidades do trabalho.

***

## Reguladores de tensão superaquecendo
### Descrição do problema
Por último, tiveram os reguladores de tensão, que estavam esquentando muito.
### Solução
Originalmente, o projeto era composto por apenas dois reguladores. Mas para aliviar os reguladores e fazê-los conduzir menos corrente, foi colocado em cada regulador, outro idêntico, em paralelo. Isso fez com que a transformação de tensão de 12V para 5V ainda fosse feita sem dificuldades, mas com a corrente dividida entre os reguladores.
Por isso, antes de fazer um projeto de PCB, é interessante sempre começar revisando as regras no software, e as alterando conforme as necessidades do trabalho.
