# Montagem do sensor ultrassônico HC - SR04

O HC-SR04 é um sensor eletrônico utilizado para medir a distância entre ele e um objeto, sem precisar encostar nele. Ele funciona por meio de ondas sonoras de alta frequência, chamadas de ultrassom, que não conseguimos ouvir.

<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/10bffa1e-2ff8-4865-b74f-6592ab19ac46" />

**Como funciona?**

O funcionamento acontece em quatro etapas:

1. Envio do sinal: o sensor emite uma onda ultrassônica.
2. Reflexão: essa onda encontra um objeto e retorna.
3. Recebimento: o sensor recebe a onda que voltou.
4. Cálculo: o sensor mede o tempo de ida e volta da onda para descobrir a distância do objeto.

**Quais são seus pinos?**

O HC-SR04 possui quatro pinos:

1. VCC: recebe a alimentação de 5V.
2. GND: é o pino de aterramento.
3. TRIG: envia o sinal para iniciar a medição.
4. ECHO: envia o sinal de retorno para que o Arduino calcule a distância.

**Principais características**

* Alimentação de 5V.
* Frequência de ultrassom de 40 kHz.
* Alcance aproximado de 2 cm até 4 metros.
* Mede distâncias sem contato físico.
* Pode ser utilizado com Arduino e outros microcontroladores compatíveis.