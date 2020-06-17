Todos os periféricos possuem portas de Vcc e de Gnd, para que sejam devidamente alimentados. A tensão em cada periférico foi definida na seção [Componentes e placas utilizadas](https://github.com/UnbDroid/Minim1/wiki/Componentes-e-placas-utilizadas).

* Módulo Sensor de cor TCS230

  Esse sensor conta com oito portas no total, sendo elas divididas em 2 portas de alimentação (Vcc e GND) e 6 portas de controle: **S0, S1, S2, S3, OE** e **OUT**.

  - As portas **S0** e **S1** são responsáveis por selecionar a escala de frequência de saída do dispositivo. A escala recomendada para o arduino é 20%, que seria justamente quando **S0** = High e **S1** = Low.
  - **S2** e **S3** também são portas de seleção e determinam qual fotodiodo será utilizado. Sendo **S2S3** = XX, temos que:

    | S2S3 | Fotodiodo |
    |---|---|
    | 00 | Vermelho |
    | 01 | Azul |
    | 10 | Sem filtro |
    | 11 | Verde |
  - A porta **Out** é a saída lógica do sensor, onde é lida a frequência de entrada no arduino, para que seja determinada a cor detectada pelo sensor.
  - A porta **OE** é uma Not(Enable), então ela desliga o sensor ao estar High. Não foi utilizada no projeto.

* Módulo Sensor Ultrassônico HC-SR04

  São duas as portas lógicas e digitais, sendo elas o **Trigger** e o **Echo**.
  - A porta **Trigger** emite ondas de ultrassom no ar e a **Echo** as recebe de volta. A distância calculada pelo sensor é calculada a partir do tempo de retorno da onda mecânica.

* Giroscópio MPU-6050

  Foram utilizadas em nosso projeto apenas as portas que dizem respeito ao giroscópio, dado que o componente MPU-6050 possui também um acelerômetro.
  - Estas foram **SDA** e **SCL**, que são pinos analógicos. Nós conectamos nas entradas **SCL** e **SDA** do próprio arduino.

* LDR

  Os LDRs foram soldados em pequenas placas auxiliares que nós soldamos, cada uma com um LED embutido. Em cada placa, havia 4 entradas:
  - Um pino digital conectado com o LED, que ficava em série com um resistor;
  - O terra do circuito;
  - Um pino analógico que capturava o valor numérico do índice de iluminação do LDR, em série com outro resistor;
  - Um pino de vcc, que alimentava o LDR e o LED.

