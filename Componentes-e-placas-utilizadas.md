Lista de componentes utilizados:
- 1 Arduino Mega
- 1 Raspberry Pi 3
- 1 Driver (INSERIR MODELO)
- 4 Fotocélulas LDR 5mm
- 3 Módulos sensores ultrassônicos (HC-SR04)
- 2 Módulos sensores de cor (TCS230)
- 2 Motores elétricos
- 4 Reguladores de tensão (INSERIR MODELO)
- 2 Switches
- 1 Giroscópio (MPU-6050)
- Resistores e capacitores diversos

A alimentação foi feita por uma bateria Li-Po de 12V, que fornecia integralmente a tensão para os dois motores elétricos. Um regulador de tensão era usado para baixar essa tensão para 5V, de forma a alimentar corretamente o Arduino, o Raspberry e os sensores ultrassônicos e de cor. A alimentação do Driver possui duas partes: a primeira é conectada com os motores e possui tensão de 12 V; a segunda, que é a parcela lógica, é alimentada pela porta de 3,3V do Arduino, que também fornece tensão ao giroscópio.

Foram usadas placas perfuradas para a confecção do circuito dos LDRs, pois era necessária uma forma de integrar em um só o LDR, LEDs, e uma conexão com o arduino. As trilhas foram feitas de solda.

Vale ressaltar a função essencial dos capacitores no projeto da placa. Eles são responsáveis por manter a tensão de saída tanto da bateria, quanto dos reguladores de tensão, o mais estável possível.


