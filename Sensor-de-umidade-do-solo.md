Nosso sensor funciona como um resistor de resistência variável, sensível a umidade. Quanto mais úmido o sensor estiver, melhor ele conduzirá corrente e, portanto, menor será a resistência. Quanto mais seco, maior a resistência. O Arduino recebe as informações de sensores como uma resposta, em volts, a aplicação de determinada corrente. Essa resposta é convertida em um número inteiro entre 0 e 1023. Assim, de acordo com a lei de Ohm, quanto maior a resistência, maior será a medida coletada pelo Arduino. Dessa maneira, temos, em tese:

1023 corresponde a 0% de umidade;

0 corresponde a 100% de umidade;

porém, precisamos testar nossos sensores e verificar essa hipótese!
Captando a leitura do Arduino, observamos uma grande flutuação dos valores, principalmente nos momentos de mudança brusca de umidade. Por isso, coletamos nossas medidas depois de alguns minutos da mudança de meio, durante 5 minutos. A frequência das medidas é 1 por segundo, então tivemos, no total, 300 valores. Medindo com o sensor fora do solo, obtivemos poucas flutuações: 1018,5 pm 0,6. Medindo com uma terra seca, tivemos 1017,7 pm 0,6. Medindo em uma terra bastante molhada, tivemos uma grande variação: (40 pm 3)*10. Essa medida deve ser refeita! Por fim, medindo com o sensor imerso na água: 379 pm 0,6. Assim, usando a função map do Arduino, que converte um valor dentro de determinado intervalo no valor correspondente em outro intervalor, podemos "converter" os valores lidos pelo Arduino em medidas de umidade!
```C++
  umidade = analogRead(pino);
  umidade = constrain(umidade, 378, 1018);
  umidade = map(umidade, 1018, 378, 0, 100.00);
```