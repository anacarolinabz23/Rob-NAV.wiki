## Instalação do sensor no Robô NAV

O sensor ultrassônico HC-SR04 foi instalado na parte frontal do chassi do Robô NAV, permitindo identificar obstáculos durante a movimentação do robô.

Sua fixação foi realizada de maneira que os dois transdutores do sensor ficassem voltados para a direção de deslocamento, possibilitando a emissão e a recepção das ondas ultrassônicas.

O sensor foi integrado ao Arduino Uno por meio de fios jumpers, utilizando as conexões digitais responsáveis pelo envio e recebimento dos sinais.

<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/10bffa1e-2ff8-4865-b74f-6592ab19ac46" />

## Integração com a programação do Arduino

O sensor HC-SR04 foi integrado ao código desenvolvido para o Robô NAV, utilizando os seguintes pinos:

- **TRIG:** pino digital 12 do Arduino, responsável pelo envio do pulso ultrassônico.
- **ECHO:** pino digital 11 do Arduino, responsável pelo recebimento do sinal de retorno.

A programação utiliza o tempo de retorno da onda ultrassônica para calcular a distância entre o robô e um possível obstáculo.

Foi estabelecido um limite de detecção de 30 cm. Quando um obstáculo é identificado dentro dessa distância, o robô interrompe seu movimento, aciona o LED indicador e executa uma manobra de desvio para a direita.

Quando não há obstáculos dentro do limite estabelecido, o robô continua seu deslocamento para frente.

## Resultado da montagem

O sensor ultrassônico foi instalado e integrado ao sistema eletrônico do Robô NAV, permitindo a identificação de obstáculos por meio da leitura de distância.

Sua utilização em conjunto com o Arduino Uno possibilita que o robô execute comandos de movimentação e desvio conforme a lógica implementada na programação.