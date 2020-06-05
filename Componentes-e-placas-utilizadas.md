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

A alimentação foi feita por uma bateria Li-Po de 12V, que fornecia integralmente a tensão para os dois motores elétricos. Um regulador de tensão era usado para baixar essa tensão para 5V, de forma a alimentar corretamente o Arduino e o Raspberry. A alimentação do driver possui duas etapas. A parte conectada com os motores possui a mesma tensão destes, 12 V. No entanto, a parcela lógica é alimentada pela porta de 3,3V proveniente do Arduino, que também fornece tensão ao giroscópio. A trilha de 5V também alimenta os sensores ultrassônicos e de cor.

Vale ressaltar a função essencial dos capacitores no projeto da placa. Eles são responsáveis por manter a tensão de saída tanto da bateria, quanto dos reguladores de tensão, constantes, ou bem próximo disso.
