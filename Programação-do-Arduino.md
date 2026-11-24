## Introdução

A programação do Robô NAV foi desenvolvida utilizando a plataforma Arduino, com o objetivo de controlar a movimentação dos motores DC e permitir a identificação de obstáculos por meio do sensor ultrassônico HC-SR04.

O código integra o sensor ultrassônico, o circuito de controle dos motores (L293D) e um LED indicador, permitindo que o robô execute comandos de movimentação conforme a distância identificada.

## Ambiente de desenvolvimento

A programação foi desenvolvida para a placa Arduino Uno, utilizando a linguagem baseada em C/C++ e as funções disponíveis na plataforma Arduino.

O código-fonte foi organizado em um arquivo próprio, com extensão `.ino`, para facilitar sua consulta e manutenção.

## Configuração dos pinos

Foram definidos os seguintes pinos do Arduino Uno para a comunicação com os componentes:

| Componente | Pino do Arduino | Função |
|---|---|---|
| Sensor HC-SR04 — ECHO | 11 | Recebe o sinal de retorno do sensor |
| Sensor HC-SR04 — TRIG | 12 | Envia o pulso ultrassônico |
| LED indicador | 13 | Indica a detecção de obstáculos |
| Motor esquerdo | 5 e 6 | Controle do sentido de rotação |
| Motor direito | 9 e 10 | Controle do sentido de rotação |

## Configuração inicial

Na função `setup()`, são configurados os pinos utilizados pelo sensor ultrassônico, pelo LED e pelos motores.

Também é iniciada a comunicação serial com velocidade de 9600 bits por segundo, permitindo acompanhar as distâncias identificadas pelo sensor durante os testes.

## Leitura do sensor ultrassônico

A função `ping()` é responsável por realizar a leitura do sensor HC-SR04.

Primeiramente, o Arduino envia um pulso pelo pino TRIG. Em seguida, o sensor retorna um sinal pelo pino ECHO, permitindo medir o tempo de retorno da onda ultrassônica.

Com base nesse tempo, o programa calcula a distância aproximada do obstáculo em centímetros.

## Lógica de movimentação

A lógica principal é executada continuamente pela função `loop()`.

O programa realiza a leitura da distância e verifica se existe algum obstáculo a menos de 30 centímetros.

- **Quando a distância é inferior a 30 cm:** o LED é acionado, os motores são parados por um segundo e, em seguida, o robô executa uma manobra para a direita.
- **Quando não há obstáculo dentro do limite definido:** o LED permanece apagado e o robô continua se movimentando para frente.

Após cada ciclo, o programa aguarda 60 milissegundos antes de realizar uma nova leitura.

## Funções de movimentação

Foram desenvolvidas funções específicas para controlar os movimentos dos motores:

- `frente()`: movimenta o robô para frente.
- `re()`: controla o movimento de ré.
- `direita()`: executa uma rotação para a direita.
- `esquerda()`: executa uma rotação para a esquerda.
- `parar()`: interrompe o acionamento dos motores.

Essas funções utilizam sinais PWM por meio de `analogWrite()`, permitindo controlar o acionamento dos motores conectados ao circuito integrado L293D.

## Código-fonte

O código completo utilizado na programação do Robô NAV está disponível no repositório GitHub, no arquivo:

**codigo/robo_nav.ino**

[[Inserir aqui o link do arquivo no GitHub.](https://github.com/anacarolinabz23/RobNAV/blob/b2b493d107d5e2503a72b3f7fb4ea9cf2ad3c0d3/codigo/robo_nav.ino)]

## Resultado da programação

A programação foi desenvolvida para integrar a leitura do sensor ultrassônico ao controle dos motores, permitindo que o Robô NAV identifique obstáculos e execute comandos de movimentação e desvio.

O código representa a lógica de funcionamento utilizada no projeto e complementa a montagem mecânica e eletrônica do robô.