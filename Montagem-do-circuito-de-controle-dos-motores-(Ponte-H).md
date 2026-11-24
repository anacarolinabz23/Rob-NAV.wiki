## Introdução

A ponte H é um circuito utilizado para controlar o sentido de rotação de motores de corrente contínua (DC), permitindo que eles realizem movimentos para frente, para trás e mudanças de direção.

No projeto Robô NAV, foi utilizado o circuito integrado L293D, responsável pelo controle dos dois motores DC instalados no chassi do robô.

## Componentes utilizados

- Arduino Uno;
- Circuito integrado L293D;
- Dois motores DC;
- Protoboard;
- Fios jumpers para as conexões;
- Fonte de alimentação para o circuito;
- Chassi do robô.

## Desenvolvimento do circuito no Tinkercad

Inicialmente, foi elaborado um esquema eletrônico no Tinkercad para representar as conexões entre o Arduino Uno, o circuito integrado L293D e os motores DC.

O circuito foi planejado para permitir que o Arduino enviasse sinais de controle ao L293D, que realiza o acionamento dos motores e possibilita controlar seus sentidos de rotação.

**Figura 1 — Esquema eletrônico da ponte H desenvolvido no Tinkercad.**

## Montagem física

Após a elaboração do esquema eletrônico, foi realizada a montagem física do circuito utilizando o circuito integrado L293D na protoboard.

Foram realizadas as conexões entre o Arduino Uno, o circuito de controle e os motores DC. Em seguida, os componentes foram instalados na estrutura do Robô NAV, integrando o sistema de movimentação à montagem do chassi.

**Figura 2 — Montagem física do circuito de controle dos motores com o L293D.**

## Funcionamento do circuito

O L293D recebe os sinais enviados pelo Arduino Uno e controla o acionamento dos motores DC.

No projeto, foram definidas as seguintes conexões de controle:

- Motor esquerdo: pinos digitais 5 e 6 do Arduino.
- Motor direito: pinos digitais 9 e 10 do Arduino.

Por meio desses pinos, o Arduino controla o sentido de rotação dos motores, permitindo executar os comandos de movimentação definidos na programação.

## Testes realizados

Após a montagem e a instalação do circuito no chassi, foram realizados testes para verificar o funcionamento do sistema de controle dos motores.

Durante essa etapa, foi possível verificar o acionamento dos motores por meio dos comandos enviados pelo Arduino, confirmando o funcionamento da montagem realizada.

**Figura 3 — Circuito de controle dos motores instalado no chassi do Robô NAV.**

## Resultado

A montagem do circuito de controle dos motores utilizando o L293D foi concluída e testada com sucesso.

A integração entre o Arduino Uno, o circuito de controle e os motores DC possibilitou implementar o sistema de movimentação do Robô NAV, permitindo o controle dos motores por meio da programação desenvolvida.
<img width="1366" height="510" alt="Robô NAV" src="https://github.com/user-attachments/assets/7aaca596-194f-47f1-959d-482569cd270f" />
<img width="2048" height="1536" alt="image" src="https://github.com/user-attachments/assets/d763e26a-4b29-4a6b-b83c-66af14b20399" />

[Robô NAV.pdf](https://github.com/user-attachments/files/35357376/Robo.NAV.pdf)
