###### Welcome to the air-control wiki!

###### EQUIPE: BRUNO, CLAUS, DANIEL, SERGIO

# Relatório do projeto

## PARTE 1 - Captura de sinal

<img src="![Image](https://github.com/user-attachments/assets/1c3c591a-36ee-45d3-b736-98247aff1dfa)" alt="im1" width="300"><br>

* A primeira etapa para a transmissão de um sinal infravermelho (IR) consiste em decodificar o sinal original. Para realizar essa captura, foi montado um circuito com um microcontrolador ESP32 conectado a um receptor IR.

* O firmware, desenvolvido no ambiente Arduino, utilizou as seguintes bibliotecas:<br>
`Arduino.h`: Biblioteca padrão do framework Arduino.<br>
`IRremote.hpp`: Biblioteca especializada na decodificação e envio de sinais infravermelhos.

**Exemplo do código:**<br>
````
#include <Arduino.h>
#include <IRremote.hpp>

// pino do emissor IR
#define IR_SEND_PIN 9

// --- COLE AQUI SEUS DUMPS PRONTO ---
// Liga
const PROGMEM char ligaAC[]     = "0000 006D ... 06C3";
// Desliga
const PROGMEM char desligaAC[]  = "0000 006D ... 06C3";
// Temperaturas 16–30°C (15 strings no total)
const PROGMEM char tempCodes[][200] = {
  /*[0]=16°C*/ "0000 006D ... 06C3",
  /*[1]=17°C*/ "0000 006D ... 06C3",
  // …
  /*[14]=30°C*/ "0000 006D ... 06C3"
};

void setup() {
  Serial.begin(115200);
  IrSender.begin(IR_SEND_PIN);
  Serial.println(F("IR AC controller ready."));
  Serial.println(F("Envie pelo Serial: ON, OFF ou TEMP xx"));
}

void loop() {
  if (!Serial.available()) return;
  String cmd = Serial.readStringUntil('\n');
  cmd.trim();

  if (cmd.equalsIgnoreCase("ON")) {
    Serial.println(F("Enviando LIGA..."));
    IrSender.sendPronto(ligaAC, 3);
  }
  else if (cmd.equalsIgnoreCase("OFF")) {
    Serial.println(F("Enviando DESLIGA..."));
    IrSender.sendPronto(desligaAC, 3);
  }
  else if (cmd.startsWith("TEMP ")) {
    int t = cmd.substring(5).toInt();
    if (t >= 16 && t <= 30) {
      uint8_t idx = t - 16;
      Serial.print(F("Enviando "));
      Serial.print(t);
      Serial.println(F("°C..."));
      IrSender.sendPronto(tempCodes[idx], 3);
    } else {
      Serial.println(F("Temperatura inválida (16-30)."));
    }
  }
  else {
    Serial.println(F("Comando desconhecido. Use ON, OFF, TEMP xx"));
  }

  delay(200);
}
````

**Sinais captados:**<br>

ON (24°C):<br>
````
Código como array C (uint16_t em micros): uint16_t rawData[199] = {5980,7520, 430,1720, 480,1720, 480,1720, 430,1770, 430,1720, 430,1720, 480,1770, 430,1670, 480,670, 530,570, 480,620, 480,620, 480,670, 430,670, 430,670, 430,670, 480,1720, 480,1720, 480,1670, 480,1670, 530,1720, 430,1770, 480,1720, 480,1720, 430,670, 480,620, 480,620, 480,670, 480,620, 480,620, 480,670, 480,620, 480,1720, 480,1720, 480,1720, 480,1720, 480,1720, 480,1720, 430,1720, 430,1770, 430,670, 480,670, 480,670, 430,670, 480,120, 130,420, 480,620, 480,670, 430,670, 480,1720, 480,1720, 480,1720, 480,620, 480,1720, 480,1720, 480,1720, 480,1720, 480,620, 530,620, 480,670, 480,1720, 430,670, 430,620, 480,620, 480,670, 430,1770, 430,1720, 430,1720, 480,670, 430,1770, 430,1720, 480,1720, 480,1720, 480,620, 480,620, 480,620, 480,1720, 430,670, 430,670, 430,670, 480,620, 480,670, 480,1670, 530,620, 480,1670, 530,670, 430,1670, 480,720, 480,620, 480,1770, 430,670, 480,1670, 480,670, 480,1670, 480,620, 480,1670, 480,1770, 430,7470, 480}; // Protocol=UNKNOWN Hash=0xC6710EC6 100 bits (incl. gap and start) received
````
OFF:<br>
````
Código como array C (uint16_t em micros): uint16_t rawData[197] = {6030,7470, 480,1720, 480,1720, 480,1670, 530,1670, 480,1670, 530,1670, 480,1670, 530,1670, 530,620, 480,670, 480,620, 480,620, 480,620, 530,570, 530,570, 530,570, 530,1670, 530,1670, 530,1670, 530,1670, 530,1620, 530,1670, 530,1670, 480,1670, 530,620, 530,570, 530,570, 530,620, 530,620, 480,620, 480,620, 530,570, 530,1670, 530,1670, 480,1720, 480,1670, 530,1670, 480,1670, 530,1670, 530,1670, 580,570, 530,570, 530,620, 530,620, 530,570, 580,570, 480,620, 480,670, 530,1620, 580,1620, 580,1620, 480,620, 530,1670, 480,1670, 530,1670, 580,1570, 580,570, 580,520, 480,670, 580,1620, 580,570, 530,570, 480,620, 530,570, 580,1620, 580,1620, 580,1620, 480,670, 530,1670, 530,1620, 580,1620, 580,1570, 530,620, 480,620, 530,570, 580,1570, 580,570, 530,570, 480,620, 480,620, 480,620, 530,1670, 530,570, 480,1770, 480,620, 530,1620, 530,620, 530,620, 480,1720, 480,620, 480,1670, 480,620, 530,1670, 480,620, 480,1670, 480,1670, 480,7520, 430}; // Protocol=PulseDistance RawData=0xD52A08F7 97 bits LSB first Gap=3276750us Duration=180450us
````
16°C:<br>
````
Código como array C (uint16_t em micros): uint16_t rawData[197] = {6130,7370, 530,1620, 580,1620, 580,1620, 530,1670, 580,1570, 580,1620, 580,1620, 580,1620, 530,620, 480,670, 530,570, 530,570, 580,520, 580,570, 480,620, 480,670, 530,1620, 580,1620, 580,1620, 530,1620, 580,1570, 580,1620, 580,1620, 580,1570, 580,570, 580,570, 480,670, 530,570, 580,520, 580,570, 480,620, 530,570, 580,1620, 580,1570, 630,1570, 580,1620, 580,1620, 530,1670, 480,1720, 480,1670, 530,620, 580,570, 530,570, 430,670, 580,520, 580,570, 580,520, 530,620, 480,1670, 530,570, 580,1620, 530,570, 530,1620, 580,1570, 580,1620, 530,1620, 580,520, 480,1770, 480,570, 580,1620, 580,520, 580,570, 480,620, 480,620, 530,1670, 580,1620, 580,1570, 580,1620, 480,1720, 480,1670, 480,1670, 480,1720, 530,620, 530,520, 580,520, 580,570, 430,670, 480,620, 530,520, 580,570, 530,620, 480,1670, 530,620, 530,1620, 530,620, 480,1670, 480,620, 480,620, 480,1720, 530,570, 530,1620, 530,620, 480,1720, 480,570, 530,1670, 530,1670, 480,7420, 530}; // Protocol=PulseDistance RawData=0xD52A00FF 97 bits LSB first Gap=3276750us Duration=180250us
````
17°C:<br>
````
Código como array C (uint16_t em micros): uint16_t rawData[197] = {6180,7320, 580,1620, 580,1620, 580,1620, 580,1570, 580,1620, 580,1620, 580,1620, 580,1570, 630,520, 530,570, 530,570, 480,620, 530,620, 530,570, 580,570, 530,570, 580,1620, 480,1720, 480,1720, 480,1670, 530,1620, 530,1670, 480,1670, 580,1570, 580,570, 480,620, 530,570, 580,520, 580,570, 530,620, 430,670, 480,620, 530,1620, 580,1620, 580,1620, 530,1670, 530,1620, 580,1620, 580,1620, 480,1720, 480,620, 580,520, 580,520, 580,520, 580,570, 480,620, 530,570, 580,520, 580,1620, 580,520, 530,1670, 530,570, 430,1770, 530,1620, 580,1620, 580,1620, 530,570, 480,1770, 480,570, 580,1620, 530,570, 530,620, 480,620, 480,620, 480,670, 480,1720, 480,1670, 480,1720, 480,1670, 530,1670, 530,1670, 530,1670, 480,1670, 480,670, 480,620, 530,570, 530,570, 480,670, 430,670, 480,620, 480,620, 530,1720, 430,620, 480,1720, 480,670, 480,1670, 480,620, 480,620, 480,1770, 430,620, 480,1720, 480,620, 480,1670, 480,620, 480,1720, 430,1720, 480,7470, 430}; // Protocol=PulseDistance RawData=0xD52A01FE 97 bits LSB first Gap=3276750us Duration=180150us
````
18°C:<br>
````
Código como array C (uint16_t em micros): uint16_t rawData[197] = {6130,7370, 580,1620, 580,1620, 580,1620, 530,1620, 480,1670, 580,1620, 580,1620, 580,1620, 580,570, 580,520, 580,520, 580,520, 580,520, 580,520, 530,620, 480,670, 530,1620, 530,1670, 480,1670, 580,1620, 580,1620, 580,1620, 580,1620, 580,1620, 580,570, 480,670, 530,570, 630,470, 580,520, 580,520, 580,520, 580,520, 580,1620, 580,1620, 580,1570, 580,1620, 580,1620, 580,1620, 580,1620, 580,1620, 530,570, 580,570, 480,620, 480,620, 480,620, 480,620, 530,570, 580,520, 580,1620, 580,520, 580,1620, 580,570, 530,1670, 480,1720, 430,1770, 480,1720, 480,620, 580,1620, 580,520, 580,1570, 580,520, 580,570, 580,520, 530,620, 430,1770, 530,570, 580,1570, 580,1620, 580,1620, 580,1620, 530,1620, 530,1620, 530,620, 530,1620, 530,620, 530,570, 480,670, 480,620, 480,620, 480,620, 480,620, 530,1670, 480,620, 480,1670, 480,670, 480,1720, 480,620, 530,570, 480,1720, 480,620, 480,1720, 480,620, 480,1720, 480,670, 430,1770, 430,1770, 430,7520, 430}; //Protocol=PulseDistance RawData=0xD52A02FD 97 bits LSB first Gap=1980700us Duration=180450us
````
19°C:<br>
````
Código como array C (uint16_t em micros): uint16_t rawData[197] = {6080,7420, 530,1670, 530,1670, 530,1670, 480,1720, 530,1620, 530,1670, 480,1670, 530,1620, 530,620, 530,570, 530,570, 530,570, 530,570, 530,570, 530,570, 530,570, 580,1620, 580,1620, 530,1670, 480,1670, 580,1620, 580,1620, 580,1620, 580,1620, 530,620, 530,570, 580,520, 580,570, 530,570, 580,570, 530,620, 480,620, 430,1770, 530,1620, 580,1620, 530,1620, 580,1620, 430,1720, 530,1620, 580,1620, 580,570, 530,570, 530,570, 580,520, 580,570, 480,670, 430,670, 480,620, 530,1670, 530,620, 530,570, 530,1670, 530,570, 530,620, 530,1670, 530,1670, 530,570, 530,1670, 530,1670, 530,620, 480,1720, 530,1620, 530,570, 480,620, 530,620, 480,620, 480,1720, 480,1720, 480,1720, 480,620, 480,1720, 480,1720, 480,1720, 480,1720, 480,670, 480,620, 480,620, 480,1720, 480,620, 480,620, 480,670, 480,1720, 480,620, 480,1720, 430,670, 480,1720, 480,620, 480,620, 480,1720, 480,620, 480,1720, 480,670, 480,1720, 480,620, 480,1670, 480,1720, 480,7470, 430}; // Protocol=PulseDistance RawData=0xD52A23DC 97 bits LSB first Gap=3276750us Duration=180550us
````
20°C:<br>
````
Código como array C (uint16_t em micros): uint16_t rawData[197] = {6080,7420, 530,1670, 530,1620, 530,1620, 530,1670, 530,1620, 530,1620, 530,1670, 530,1670, 580,570, 530,570, 580,570, 530,570, 530,570, 530,570, 530,570, 580,570, 530,1670, 530,1670, 530,1670, 530,1670, 530,1670, 530,1670, 530,1620, 530,1670, 530,620, 480,620, 530,570, 530,570, 480,620, 530,570, 530,620, 480,620, 480,1720, 480,1670, 530,1620, 580,1620, 580,1620, 580,1620, 480,1670, 480,1720, 530,570, 530,570, 530,620, 480,620, 480,620, 530,620, 480,620, 530,570, 530,1670, 530,570, 530,620, 530,1670, 530,570, 530,520, 580,1670, 530,1620, 580,570, 530,1670, 530,1670, 480,620, 530,1670, 530,1670, 530,620, 480,620, 530,1720, 480,1720, 480,620, 530,1670, 530,1670, 530,570, 530,1670, 530,1670, 480,620, 530,620, 530,1670, 480,620, 480,620, 530,1670, 530,570, 530,570, 530,620, 480,1720, 480,620, 480,1720, 480,620, 480,1670, 530,620, 480,620, 530,1720, 480,570, 530,1720, 480,620, 480,1720, 480,670, 480,1720, 430,1720, 480,7470, 480}; // Protocol=PulseDistance RawData=0xD52A24DB 97 bits LSB first Gap=3276750us Duration=180600us
````
21°C:<br>
````
Código como array C (uint16_t em micros): uint16_t rawData[197] = {6080,7420, 430,1770, 530,1670, 530,1670, 530,1670, 480,1720, 430,1720, 580,1620, 530,1670, 480,620, 580,570, 530,570, 530,570, 530,570, 580,520, 580,520, 580,520, 580,1620, 480,1720, 530,1620, 580,1620, 580,1620, 530,1670, 480,1670, 530,1670, 530,620, 530,570, 530,570, 530,570, 530,620, 530,570, 530,570, 530,570, 530,1670, 530,1620, 580,1670, 530,1620, 530,1670, 430,1720, 530,1620, 580,1620, 580,570, 530,570, 580,520, 580,570, 530,570, 530,620, 430,670, 530,570, 530,1670, 530,620, 530,570, 530,1670, 530,570, 580,570, 530,1670, 530,1620, 580,570, 530,1670, 530,1670, 530,570, 530,1670, 530,1670, 530,570, 530,620, 530,570, 530,1670, 530,520, 580,1620, 530,1670, 530,620, 530,1670, 480,1720, 480,1720, 480,620, 480,1720, 480,670, 480,620, 480,1720, 480,670, 480,670, 480,620, 480,1720, 480,670, 480,1720, 430,670, 430,1720, 480,620, 480,620, 480,1720, 480,620, 480,1720, 480,620, 480,1770, 430,670, 430,1720, 430,1720, 480,7470, 430}; // Protocol=PulseDistance RawData=0xD52A25DA 97 bits LSB first Gap=3276750us Duration=180550us
````
22°C:<br>
````
Código como array C (uint16_t em micros): uint16_t rawData[197] = {6130,7370, 480,1720, 530,1670, 530,1670, 530,1670, 530,1670, 480,1720, 530,1670, 530,1670, 530,570, 580,570, 530,570, 580,520, 580,570, 580,520, 530,570, 530,570, 580,1620, 580,1670, 530,1670, 480,1670, 530,1670, 580,1620, 580,1620, 580,1620, 530,620, 530,570, 530,570, 530,570, 530,570, 580,520, 580,520, 530,570, 580,1620, 480,1670, 580,1620, 580,1620, 580,1620, 580,1620, 580,1620, 530,1670, 430,670, 480,670, 480,620, 530,570, 580,570, 530,570, 530,570, 580,520, 580,1620, 580,520, 580,570, 530,1620, 580,570, 530,570, 530,1670, 530,1620, 530,620, 530,1670, 530,1670, 530,570, 530,1670, 530,1670, 530,570, 580,570, 530,1670, 530,570, 530,620, 530,1670, 530,1620, 580,570, 530,1620, 580,1620, 580,570, 530,1670, 530,1670, 530,570, 530,570, 530,1670, 530,570, 530,570, 530,620, 480,1670, 530,570, 530,1670, 530,570, 530,1670, 480,620, 480,670, 480,1720, 480,620, 480,1670, 480,620, 480,1720, 480,620, 480,1720, 480,1720, 480,7470, 480}; // Protocol=PulseDistance RawData=0xD52A26D9 97 bits LSB first Gap=3276750us Duration=180700us
````
23°C:<br>
````
Código como array C (uint16_t em micros): uint16_t rawData[197] = {6080,7370, 580,1670, 480,1670, 530,1670, 530,1670, 480,1720, 480,1670, 580,1620, 580,1620, 580,570, 530,570, 580,520, 580,570, 530,570, 530,570, 530,570, 580,570, 530,1670, 530,1670, 480,1720, 430,1720, 530,1670, 530,1670, 530,1670, 480,1720, 430,670, 480,670, 480,620, 480,620, 480,620, 480,620, 530,570, 530,570, 480,1720, 480,1670, 580,1620, 580,1620, 580,1620, 580,1620, 530,1670, 530,1670, 480,670, 480,620, 530,570, 580,570, 530,570, 530,570, 580,520, 580,570, 530,1670, 530,570, 530,570, 530,1670, 530,570, 530,570, 530,1670, 530,1670, 530,620, 530,1670, 530,1670, 530,570, 530,1670, 530,1670, 530,620, 480,620, 480,620, 530,620, 480,670, 480,1670, 480,1720, 480,670, 480,1720, 480,1670, 480,1720, 480,1720, 480,1720, 480,620, 480,670, 480,1720, 480,620, 480,620, 480,670, 480,1670, 480,620, 480,1720, 480,670, 480,1720, 480,620, 480,620, 430,1770, 430,670, 430,1720, 430,670, 480,1720, 480,620, 480,1720, 480,1720, 430,7520, 430}; // Protocol=PulseDistance RawData=0xD52A27D8 97 bits LSB first Gap=3276750us Duration=180650us
````
24°C:<br>
````
Código como array C (uint16_t em micros): uint16_t rawData[197] = {6030,7420, 530,1720, 480,1670, 530,1670, 480,1720, 480,1720, 480,1670, 480,1720, 480,1720, 480,620, 480,620, 480,620, 530,570, 530,570, 530,570, 530,570, 530,570, 530,1670, 480,1720, 480,1720, 480,1720, 480,1720, 480,1670, 480,1720, 480,1720, 480,620, 480,620, 480,620, 480,620, 480,620, 530,570, 530,570, 530,620, 480,1720, 480,1720, 480,1720, 480,1720, 480,1670, 530,1670, 480,1720, 480,1670, 480,620, 530,570, 530,620, 480,620,480,620, 530,570, 530,620, 480,620, 480,1720, 480,620, 480,670, 480,1720, 480,570, 530,620, 530,1620, 530,1670, 530,620, 530,1670, 480,1670, 530,620, 480,1720, 480,1720, 480,620, 480,570, 530,1670, 530,1670, 480,1720, 480,620, 480,1720, 480,620, 530,1670, 530,1670, 530,620, 480,620, 530,620, 530,1720, 480,620, 480,1720, 480,620, 480,620, 530,620, 480,1670, 480,620, 480,1720, 480,620, 480,1720, 480,620, 480,620, 480,1720, 480,670, 480,1720, 430,670, 430,1770, 430,620, 480,1720, 480,1720, 480,7470, 430}; // Protocol=PulseDistance RawData=0xD52A28D7 97 bits LSB first Gap=3276750us Duration=180350u
````
25°C:<br>
````
Código como array C (uint16_t em micros): uint16_t rawData[197] = {6080,7420, 530,1670, 530,1620, 530,1670, 530,1620, 530,1620, 530,1670, 580,1620, 580,1620, 580,570, 530,570, 580,520, 580,520, 580,520, 580,570, 530,570, 530,570, 530,1670, 530,1670, 480,1720, 480,1720, 480,1670, 580,1620, 580,1620, 580,1620, 580,570, 530,570, 530,570, 580,520, 580,570, 530,570, 530,620, 530,570, 480,1670, 580,1620, 580,1620, 580,1620, 530,1620, 480,1670, 580,1620, 530,1620, 530,620, 530,570, 530,570, 530,620, 530,570, 530,570, 480,670, 480,670, 480,1720, 480,620, 480,620, 530,1670, 530,570, 530,570, 530,1670, 530,1620, 530,620, 530,1670, 480,1720, 480,670, 480,1720, 480,1720, 480,620, 480,670, 480,620, 480,1720, 480,1720, 480,670, 480,1720, 480,670, 480,1720, 480,1720, 480,1720, 430,670, 430,670, 430,1770, 430,670, 480,1720, 480,620, 480,620, 480,670, 480,1720, 480,620, 480,1720, 480,620, 480,1720, 480,620, 480,620, 430,1770, 430,670, 430,1770, 430,670, 430,1770, 430,670, 430,1770, 380,1770, 430,7520, 380}; // Protocol=PulseDistance RawData=0xD52A29D6 97 bits LSB first Gap=3276750us Duration=180500us
````
26°C:<br>
````
Código como array C (uint16_t em micros): uint16_t rawData[197] = {6080,7420, 530,1670, 530,1620, 530,1620, 530,1670, 580,1620, 580,1620, 580,1620, 530,1670, 430,720, 480,620, 480,620, 430,620, 480,620, 530,570, 480,670, 480,620, 430,1770, 530,1670, 530,1670, 530,1670, 530,1670, 530,1670, 530,1670, 480,1720, 430,670, 530,570, 530,570, 480,620, 480,620, 430,670, 480,670, 480,620, 530,1670, 480,1720, 430,1720, 530,1620, 580,1620, 530,1670, 530,1670, 430,1720, 530,570, 530,570, 480,670, 530,620, 530,570, 530,570, 530,620, 530,570, 530,1670, 530,620, 530,570, 530,1670, 530,570, 480,670, 530,1670, 480,1670, 530,620, 430,1720, 530,1670, 530,570, 480,1770, 480,1670, 530,570, 530,570, 480,1770, 430,670, 530,1670, 480,620, 530,1670, 480,620, 580,1620, 580,1620, 580,570, 530,1620, 530,570, 580,1620, 530,570, 530,1670, 530,570, 530,570, 530,620, 530,1620, 580,520, 580,1620, 580,520, 580,1620, 530,620, 480,670, 480,1720, 480,620, 530,1670, 530,620, 530,1670, 480,620, 480,1670, 480,1720, 430,7470, 480}; // Protocol=PulseDistance RawData=0xD52A2AD5 97 bits LSB first Gap=3276750us Duration=180500us
````
27°C:<br>
````
Código como array C (uint16_t em micros): uint16_t rawData[197] = {6080,7420, 430,1770, 530,1670, 530,1620, 580,1670, 530,1670, 480,1670, 530,1670, 530,1670, 530,570, 580,520, 580,570, 530,570, 580,520, 580,520, 580,570, 530,570, 530,1670, 530,1670, 530,1670, 530,1670, 530,1670, 480,1720, 430,1770, 480,1670, 580,570, 480,670, 430,670, 480,620, 530,570, 530,620, 530,570, 580,520, 580,1620, 580,1620, 530,1670, 430,1720, 530,1670, 530,1670, 530,1670, 530,1670, 530,570, 530,620, 530,570, 530,570, 480,670, 480,620, 480,620, 480,620, 480,1720, 430,670, 430,670, 430,1770, 430,670, 530,620, 530,1670, 530,1670, 530,570, 580,1620, 580,1620, 580,520, 580,1620, 580,1620, 580,520, 530,620, 530,570, 530,620, 530,1670, 530,620, 430,1720, 480,620, 480,1720, 480,1720, 480,1720, 480,1720, 480,620, 480,1720, 480,620, 480,1720, 480,620, 480,670, 480,620, 530,1670, 530,620, 530,1670, 480,570, 530,1670, 480,620, 480,620, 480,1720, 480,620, 480,1720, 480,620, 480,1670, 480,620, 480,1670, 480,1670, 480,7470, 480}; // Protocol=PulseDistance RawData=0xD52A2BD4 97 bits LSB first Gap=3276750us Duration=180600us
````
28°C:<br>
````
Código como array C (uint16_t em micros): uint16_t rawData[197] = {6130,7370, 480,1720, 430,1720, 580,1620, 530,1620, 480,1670, 580,1620, 580,1620, 580,1620, 480,620, 530,570, 530,570, 480,620, 480,620, 530,570, 530,570, 530,570, 530,1670, 530,1620, 580,1670, 530,1670, 430,1720, 530,1670, 530,1620, 580,1670, 530,570, 530,620, 530,570, 530,570, 530,670, 480,620, 430,670, 430,670, 530,1670, 480,1720, 430,1770, 530,1670, 530,1620, 530,1670, 530,1620, 480,1670, 530,620, 480,620, 480,620, 480,670, 530,570, 580,570, 530,570, 530,570, 580,1620, 580,1620, 530,570, 530,1670, 530,620, 480,620, 480,1720, 480,1720, 480,620, 530,620, 480,1720, 480,620, 480,1720, 480,1720, 480,670, 480,670, 480,1720, 480,1720, 430,670, 480,670, 430,1770, 430,670, 480,1720, 480,1720, 480,620, 480,620, 480,1720, 480,1720, 480,620, 480,1720, 480,620, 480,670, 430,670, 480,1720, 430,720, 430,1770, 430,670, 430,1770, 430,670, 430,720, 430,1770, 430,670, 430,1770, 430,720, 380,1770, 430,670, 430,1770, 380,1770, 380,7570, 380}; // Protocol=PulseDistance RawData=0xD52A2CD3 97 bits LSB first Gap=3276750us Duration=180550us
````
29°C:<br>
````
Código como array C (uint16_t em micros): uint16_t rawData[197] = {6080,7370, 580,1620, 580,1620, 580,1670, 530,1670, 430,1720, 530,1670, 530,1670, 530,1670, 480,620, 530,570, 530,570, 480,620, 480,620, 430,670, 480,620, 530,570, 530,1670, 530,1670, 530,1670, 530,1670, 530,1620, 430,1770, 530,1670, 530,1670, 530,570, 580,520, 580,520, 580,570, 530,570, 530,570, 530,570, 580,520, 580,1620, 580,1620, 580,1620, 580,1620, 580,1620, 480,1670, 530,1670, 530,1620, 580,570, 530,570, 580,520, 580,520, 580,570, 480,670, 430,670, 480,620, 530,1670, 530,570, 530,570, 480,1720, 480,620, 530,620, 530,1670, 480,1670, 430,720, 480,1720, 480,1670, 480,620, 480,1720, 480,1720, 480,670, 480,620, 580,570, 530,1670, 530,570, 580,570, 530,1670, 530,570, 480,1720, 480,1720, 530,1670, 530,570, 530,1670, 530,1670, 530,620, 480,1720, 430,720, 480,620, 530,570, 580,1620, 580,570, 530,1670, 530,570, 530,1670, 530,570, 530,570, 530,1670, 480,670, 480,1720, 480,620, 480,1720, 480,570, 530,1670, 480,1670, 480,7470, 480}; // Protocol=PulseDistance RawData=0xD52A2DD2 97 bits LSB first Gap=3276750us Duration=180600us
````
30°C:<br>
````
Código como array C (uint16_t em micros): uint16_t rawData[197] = {6130,7370, 530,1670, 480,1720, 530,1670, 530,1670, 530,1670, 430,1720, 530,1620, 530,1670, 480,620, 430,720, 480,620, 430,670, 430,620, 480,620, 530,570, 530,570, 530,1670, 580,1620, 580,1620, 580,1620, 530,1670, 430,1720, 530,1670, 580,1620, 580,570, 530,570, 580,520, 580,520, 480,720, 480,620, 530,570, 530,570, 530,1670, 480,1720, 480,1670, 580,1620, 580,1620, 530,1620, 430,1770, 480,1670, 530,620, 530,570, 530,570, 530,570, 480,670, 530,620, 530,570, 530,570, 530,1670, 530,570, 530,620, 530,1670, 530,520, 580,520, 580,1620, 580,1620, 530,570, 580,1620, 580,1620, 430,670, 580,1620, 530,1670, 430,670, 530,620, 530,1670, 530,570, 580,570, 530,570, 530,1670, 580,570, 480,1720, 480,1720, 530,620, 430,1770, 430,1770, 430,1720, 480,670, 530,1670, 480,620, 580,570, 530,570, 580,1620, 580,570, 530,1670, 530,570, 480,1720, 530,570, 480,620, 480,1720, 480,670, 480,1720, 480,620, 530,1670, 530,570, 530,1670, 480,1670, 480,7470, 480}; // Protocol=PulseDistance RawData=0xD52A2ED1 97 bits LSB first Gap=3276750us Duration=180650us
````
31°C:<br>
````
Código como array C (uint16_t em micros): uint16_t rawData[197] = {6080,7420, 430,1770, 530,1670, 530,1670, 530,1670, 480,1720, 480,1670, 530,1620, 530,1620, 530,620, 430,720, 480,620, 430,670, 430,620, 530,620, 430,670, 480,620, 530,1670, 530,1670, 530,1670, 530,1670, 530,1670, 530,1620, 530,1670, 530,1670, 530,620, 530,570, 530,570, 530,570, 530,620, 530,570, 480,620, 530,570, 480,1720, 530,1670, 530,1670, 530,1670, 530,1670, 530,1670, 530,1670, 530,1620, 530,620, 430,670, 480,620, 430,720, 480,570, 530,620, 530,620, 530,520, 580,1620, 580,520, 580,570, 530,1670, 530,570, 530,570, 580,1620, 580,1620, 580,570, 530,1670, 530,1620, 580,570, 530,1670, 530,1620, 480,620, 530,570, 530,620, 530,570, 580,570, 530,570, 580,1620, 530,570, 530,1670, 530,1670, 530,1670, 530,1620, 580,1620, 580,1620, 530,570, 530,1670, 530,570, 580,570, 530,570, 580,1620, 530,570, 530,1670, 530,570, 530,1670, 530,620, 480,620, 480,1720, 480,670, 480,1670, 480,620, 530,1720, 430,620, 530,1720, 480,1670, 480,7470, 480}; // Protocol=PulseDistance RawData=0xD52A2FD0 97 bits LSB first Gap=3276750us Duration=180600us
````
32°C:<br>
````
Código como array C (uint16_t em micros): uint16_t rawData[197] = {6080,7420, 480,1720, 480,1720, 530,1620, 580,1670, 530,1670, 430,1720, 530,1670, 580,1620, 580,570, 530,570, 580,570, 530,570, 580,520, 580,570, 530,570, 530,570, 530,1670, 530,1670, 530,1670, 530,1620, 530,1670, 530,1670, 530,1670, 480,1720, 480,620, 530,570, 480,620, 430,670, 430,720, 480,620, 480,620, 480,620, 530,1670, 480,1720, 480,1720, 530,1670, 530,1670, 530,1670, 530,1670, 530,1620, 480,670, 480,620, 530,620, 530,570, 530,570, 530,570, 530,620, 530,570, 530,1670, 530,570, 530,570, 530,1670, 530,570, 530,570, 530,1670, 530,1670, 530,570, 530,1670, 530,1720, 480,570, 530,1670, 530,1670, 530,620, 480,620, 480,1720, 480,1720, 480,1720, 480,1670, 480,670, 480,570, 480,1720, 480,1720, 480,670, 480,620, 480,670, 480,620, 480,1720, 480,1720, 480,620, 480,670, 480,620, 480,1720, 480,620, 480,1720, 430,670, 480,1720, 480,670, 430,670, 430,1770, 430,670, 430,1770, 430,670, 430,1770, 430,670, 430,1770, 430,1770, 430,7470, 480}; // Protocol=PulseDistance RawData=0xD52A30CF 97 bits LSB first Gap=3276750us Duration=180700us
````

***

## PARTE 2 - Teste de sinal

* A fase subsequente consistiu na validação do sinal de transmissão. Para isso, o circuito com o ESP32 foi modificado para incluir um emissor IR. Um osciloscópio foi empregado para analisar o sinal de saída e garantir sua integridade.<br>

<img src="https://github.com/user-attachments/assets/1a7eb94c-db18-47ce-afd7-797c07a52612" alt="im1" width="700"><br><br>


* Uma vez validada a forma de onda do sinal em osciloscópio, foi necessário verificar sua eficácia em um cenário prático. Dessa forma, o conjunto ESP32 e emissor IR foi direcionado ao ar condicionado para testar o acionamento real do aparelho por meio dos sinais transmitidos.

<img src="https://github.com/user-attachments/assets/e6a48ee2-8c3a-4a63-bf07-755a7f24d11d" alt="im1" width="600"><br>
<img src="https://github.com/user-attachments/assets/bbd6a786-4788-4912-b70b-0c8020d2a8e4" alt="im1" width="300"> <img src="https://github.com/user-attachments/assets/d2256226-a499-4845-893e-90e5ede9c93a" alt="im1" width="300"><br><br>

* Com isso, o teste de sinal, foi concluído.

***

## PARTE 3 - Desenvolvimento do código na placa HTNB32L<br>

>### FILE: `main.c`: <br>

* A função `main_entry` serve como o ponto de entrada principal da aplicação embarcada. Sua responsabilidade é realizar a inicialização sequencial do hardware e do sistema operacional de tempo real (RTOS), transferindo o controle para o escalonador de tarefas ao final do processo.

````
void main_entry(void) {
    // printf("INICIAR");

    BSP_CommonInit();   // init das libs da board
    //HT_GPIO_InitLed();  // config gpi para o led
    pwm_config();       // config do Pwm 
    
    osKernelInitialize();   // init dom kernel do freeRTOS
    // setvbuf(stdout, NULL, _IONBF, 0); //
    
    registerAppEntry(appInit, NULL);   //  inicializa as tasks
    if (osKernelGetState() == osKernelReady) {  
        osKernelStart();  // Start the RTOS Kernel scheduler
    }
    while(1);
}
````


#### Sequência de Execução

1.  **Inicialização de Hardware**: A execução começa com chamadas para inicializar os periféricos de hardware.
    * `BSP_CommonInit()`: Inicializa as bibliotecas de suporte da placa (Board Support Package), configurando clocks e outros recursos essenciais do microcontrolador.
    * `pwm_config()`: Configura os periféricos de PWM (Pulse Width Modulation) para uso posterior pela aplicação.

2.  **Inicialização do Sistema Operacional**: Uma vez que o hardware base está configurado, a função prepara o ambiente do RTOS.
    * `osKernelInitialize()`: Inicializa o kernel do sistema operacional (FreeRTOS), mas ainda não inicia a execução das tarefas.
    * `registerAppEntry(appInit, NULL)`: Registra a função `appInit` como a rotina principal de inicialização da aplicação. `appInit` é responsável por criar as tarefas específicas do programa.

3.  **Início do Escalonador**: Com tudo preparado, o controle é entregue ao RTOS.
    * `osKernelStart()`: Inicia o escalonador de tarefas do RTOS. A partir deste ponto, o sistema operacional assume o controle do processador e começa a gerenciar a execução das tarefas criadas em `appInit`. A execução do código deixa de ser sequencial e passa a ser gerenciada pelas prioridades das tarefas.

4.  **Loop Infinito**: A linha `while(1);` é um loop infinito que garante que a função `main_entry` nunca retorne. Em sistemas embarcados, a função principal não deve terminar, pois isso poderia levar a um comportamento indefinido do sistema. O controle efetivo da CPU já foi transferido para o escalonador do RTOS.  
<br>

#### HT_MQTTExampleTask1 - Task iniciada pelo appInit

A `HT_MQTTExampleTask1` é a tarefa principal de inicialização da aplicação. Sua função é orquestrar o processo de conexão à rede celular e, uma vez conectada, coletar informações vitais sobre o estado da rede antes de transferir o controle para a lógica principal da aplicação MQTT (`HT_Fsm`).

````
static void HT_MQTTExampleTask1(void *arg){
    eventCallbackMessage_t *queueItem = NULL;

        int32_t ret;
    uint8_t psmMode = 0, actType = 0;
    uint16_t tac = 0;
    uint32_t tauTime = 0, activeTime = 0, cellID = 0, nwEdrxValueMs = 0, nwPtwMs = 0;


    registerPSEventCallback(NB_GROUP_ALL_MASK, registerPSUrcCallback);
    psEventQueueHandle = xQueueCreate(APP_EVENT_QUEUE_SIZE, sizeof(eventCallbackMessage_t*));
    if (psEventQueueHandle == NULL) {
        printf("psEventQueue create error!\n");
        return;
    }
    HT_TRACE(UNILOG_MQTT, mqttAppTask1, P_INFO, 0, "first time run mqtt example");
    HAL_USART_InitPrint(&huart1, GPR_UART1ClkSel_26M, uart_cntrl, 115200);
    printf("HTNB32L-XXX Minimal Subscriber. Aguardando SIM card...\n");

    
    while(!simReady) osDelay(500);

    printf("SIM card pronto. Configurando APN...\n");
    
    PsAPNSetting apnSetting;
    apnSetting.cid = 0;
    apnSetting.apnLength = strlen("iot.datatem.com.br");
    strcpy((char *)apnSetting.apnStr, "iot.datatem.com.br");
    apnSetting.pdnType = CMI_PS_PDN_TYPE_IP_V4V6;
    appSetAPNSettingSync(&apnSetting, &apnSetting.cid);

    printf("Aguardando conexao com a rede celular...\n");

    if (xQueueReceive(psEventQueueHandle, &queueItem, portMAX_DELAY)) {
        if (queueItem->messageId == QMSG_ID_NW_IPV4_READY)
         {
            printf("Rede Celular Conectada! Iniciando aplicacao MQTT...\n\n");

            appGetImsiNumSync((CHAR *)gImsi);
                    HT_STRING(UNILOG_MQTT, mqttAppTask2, P_SIG, "IMSI = %s", gImsi);
                
                    appGetNetInfoSync(gCellID, &gNetworkInfo);
                    if ( NM_NET_TYPE_IPV4 == gNetworkInfo.body.netInfoRet.netifInfo.ipType)
                        HT_TRACE(UNILOG_MQTT, mqttAppTask3, P_INFO, 4,"IP:\"%u.%u.%u.%u\"", ((UINT8 *)&gNetworkInfo.body.netInfoRet.netifInfo.ipv4Info.ipv4Addr.addr)[0],
                                                                      ((UINT8 *)&gNetworkInfo.body.netInfoRet.netifInfo.ipv4Info.ipv4Addr.addr)[1],
                                                                      ((UINT8 *)&gNetworkInfo.body.netInfoRet.netifInfo.ipv4Info.ipv4Addr.addr)[2],
                                                                      ((UINT8 *)&gNetworkInfo.body.netInfoRet.netifInfo.ipv4Info.ipv4Addr.addr)[3]);
                    ret = appGetLocationInfoSync(&tac, &cellID);
                    HT_TRACE(UNILOG_MQTT, mqttAppTask4, P_INFO, 3, "tac=%d, cellID=%d ret=%d", tac, cellID, ret);
                    //edrxModeValue = CMI_MM_ENABLE_EDRX_AND_ENABLE_IND;
                    actType = CMI_MM_EDRX_NB_IOT;
                    //reqEdrxValueMs = 20480;
                    // appSetEDRXSettingSync(edrxModeValue, actType, reqEdrxValueMs);
                    ret = appGetEDRXSettingSync(&actType, &nwEdrxValueMs, &nwPtwMs);
                    HT_TRACE(UNILOG_MQTT, mqttAppTask5, P_INFO, 4, "actType=%d, nwEdrxValueMs=%d nwPtwMs=%d ret=%d", actType, nwEdrxValueMs, nwPtwMs, ret);

                    psmMode = 1;
                    tauTime = 4000;
                    activeTime = 30;

                    {
                        appGetPSMSettingSync(&psmMode, &tauTime, &activeTime);
                        HT_TRACE(UNILOG_MQTT, mqttAppTask6, P_INFO, 3, "Get PSM info mode=%d, TAU=%d, ActiveTime=%d", psmMode, tauTime, activeTime);
                    }

            
            //Chama a lógica principal do arquivo HT_Fsm.c 
            HT_Fsm(); 
        }
        free(queueItem);
    }
    osDelay(pdMS_TO_TICKS(100));
}
````

#### Fluxo de Execução

A operação da task é dividida em três estágios lógicos:

##### 1. Preparação e Conexão à Rede

Neste primeiro estágio, a task prepara o ambiente e aguarda as condições necessárias para a conexão.

* **Inicialização de RTOS e Hardware**: A task começa criando uma **fila** (`xQueueCreate`) para comunicação assíncrona de eventos e registrando uma **função de callback** (`registerPSEventCallback`) que será acionada por eventos do modem. Em seguida, inicializa a interface serial (`HAL_USART_InitPrint`) para logging.
* **Espera pelo SIM Card**: A execução é pausada com `osDelay` em um loop `while(!simReady)`, aguardando que o callback sinalize que o SIM card foi detectado e está pronto para uso.
* **Configuração da APN**: A task define o Ponto de Acesso à Rede (APN) da operadora (`iot.datatem.com.br`).
* **Espera pela Conexão**: A task entra em estado de bloqueio eficiente com `xQueueReceive`, aguardando uma mensagem na fila. Esta mensagem, `QMSG_ID_NW_IPV4_READY`, é enviada pelo callback quando o modem estabelece com sucesso uma conexão de dados e obtém um endereço IP.

##### 2. Coleta de Informações de Diagnóstico

Após receber a confirmação de que a rede está ativa, a task executa uma série de chamadas síncronas para consultar o modem e registrar um panorama completo do status da conexão.

##### 3. Transição para a Lógica Principal

Com a rede conectada e todas as informações de diagnóstico registradas, a task finaliza sua responsabilidade de inicialização e chama
a função **`HT_Fsm()`**<br><br>


>### FILE: `Fsm.c`:<br>

#### **Função de Inicialização do Sistema: `HT_Fsm`**

#### Objetivo

* A função `HT_Fsm` é responsável pela inicialização e orquestração de todos os serviços e tarefas do firmware. Ela executa uma sequência de configuração que estabelece a comunicação via MQTT e prepara o ambiente para a operação concorrente das tarefas do sistema operacional de tempo real (RTOS).<br><br>


#### 1\. Criação das Filas de Mensagens

A primeira ação é a alocação de recursos para comunicação entre as tarefas.

```c
// Cria as "Caixas de Entrada" (Filas) para cada tarefa especialista
estadoQueueHandle = osMessageQueueNew(5, sizeof(char[64]), NULL);      // Fila para 5 mensagens de estado
temperaturaQueueHandle = osMessageQueueNew(5, sizeof(char[64]), NULL); // Fila para 5 mensagens de temperatura
```

Duas filas de mensagens são criadas usando a chamada `osMessageQueueNew`. Cada fila funciona como um buffer seguro (uma "caixa de entrada") para até 5 mensagens de 64 bytes. Este mecanismo permite que as tarefas comuniquem-se de forma assíncrona e segura, desacoplando o produtor da informação do consumidor.

#### 2\. Conexão com o Broker MQTT

Em seguida, o sistema tenta estabelecer a conexão com a rede MQTT.

```c
// 1. Conecta ao Broker MQTT
if (HT_MQTT_Connect(...) != 0) {
    printf("ERRO FATAL: Nao foi possivel conectar ao Broker MQTT.\n");
    while(1) osDelay(5000);
}
printf("Conectado ao Broker MQTT com sucesso!\n");
```

A função `HT_MQTT_Connect` é chamada uma única vez. Diferente de uma abordagem com laços de repetição, esta implementação adota uma estratégia de "falha rápida". Se a conexão não for estabelecida (`!= 0`), o sistema informa um erro fatal e entra em um laço infinito (`while(1)`), efetivamente **interrompendo o processo de inicialização**. O sistema ficará parado neste ponto e não prosseguirá.

#### 3\. Inscrição nos Tópicos MQTT

Com a conexão bem-sucedida, o firmware se inscreve nos tópicos de interesse.

```c
// 2. Inscreve-se nos DOIS tópicos, usando a mesma função "Recepcionista"
printf("Inscrevendo-se nos topicos...\n");
MQTTSubscribe(&mqttClient, SUBSCRIBE_TOPIC_ESTADO, QOS0, OnMessageReceived_Dispatcher);
MQTTSubscribe(&mqttClient, SUBSCRIBE_TOPIC_TEMPERATURA, QOS0, OnMessageReceived_Dispatcher);
printf("Inscricoes realizadas.\n\n");
```

A inscrição é realizada para o tópico de temperatura e estado, utilizando a função `OnMessageReceived_Dispatcher` como callback. Esta função atuará como um "recepcionista", recebendo as mensagens dos tópicos e, presumivelmente, encaminhando-as para a `temperaturaQueueHandle` ou `estadoQueueHandle` para serem processadas pela tarefa especialista.

#### 4\. Início das Tarefas do RTOS

A etapa final da configuração é a criação das tarefas que executarão a lógica principal do sistema.

```c
// 3. Inicia todas as tarefas necessárias
    // Tarefa Telefonista (Yield)
    memset(&task_attr, 0, sizeof(task_attr));
    task_attr.name = "YieldTask";
    task_attr.stack_size = 2048;
    task_attr.priority = osPriorityNormal;
    osThreadNew(YieldTask, NULL, &task_attr);

    // Tarefa Especialista de Estado
    memset(&task_attr, 0, sizeof(task_attr));
    task_attr.name = "EstadoTask";
    task_attr.stack_size = 2048;
    task_attr.priority = osPriorityNormal;
    osThreadNew(EstadoTask, NULL, &task_attr);

    Tarefa Especialista de Temperatura
    memset(&task_attr, 0, sizeof(task_attr));
    task_attr.name = "TemperaturaTask";
    task_attr.stack_size = 1024 * 5;
    task_attr.priority = osPriorityNormal;
    osThreadNew(TemperaturaTask, NULL, &task_attr);
```


#### Comportamento Final da Tarefa

Após iniciar todos os componentes, a tarefa `HT_Fsm` cede o controle do processador e entra em um estado de espera indefinido.

```c
printf("Sistema pronto. Todas as tarefas estao rodando em paralelo.\n");
while (1)
{
    osDelay(pdMS_TO_TICKS(10000000000000));
}
```

A chamada `osDelay` com um valor extremamente alto tem o efeito prático de suspender a tarefa `HT_Fsm` permanentemente. Ela já cumpriu seu propósito de configurar o sistema, e agora permanece ociosa para permitir que o escalonador do RTOS dedique todos os recursos de CPU às tarefas especialistas ativas.<br><br>

>### **FILE: HT_PWM.c:**<br><br>

#### Módulo de Controle PWM

Este conjunto de funções gerencia a geração de um sinal PWM (Pulse Width Modulation), essencial para a modulação de um sinal infravermelho (IR), simulando o comportamento de um controle remoto.<br>

#### `Timer_ISR()`

Esta é a Rotina de Serviço de Interrupção (ISR) do timer. Ela é acionada periodicamente pelo hardware, define a flag global `update` como `1` para sinalizar que um evento de tempo ocorreu, e então limpa a flag de interrupção para permitir que futuras interrupções aconteçam.

```c
void Timer_ISR()
{
    if (TIMER_GetInterruptFlags(TIMER_INSTANCE) & TIMER_Match0InterruptFlag)
    {
        update = 1;
        TIMER_ClearInterruptFlags(TIMER_INSTANCE, TIMER_Match0InterruptFlag);
    }
}
```

#### `pwm_config()`

Esta função realiza a configuração inicial e completa do hardware para a geração do sinal PWM. Suas responsabilidades incluem configurar o pino de saída, definir o clock do módulo e estabelecer os parâmetros do sinal, como a frequência (38kHz) e o duty cycle.

```c
void pwm_config(void)
{
    // unsigned int dutyCycle = PWM_INIT_DUTY_CYCLE_PERCENT;

    printf("TIMER Example Start\r\n");

    // PWM out pin config
    pad_config_t config;

    PAD_GetDefaultConfig(&config);
    config.mux = PWM_OUT_ALT_SEL;
    PAD_SetPinConfig(PWM_OUT_PIN, &config);

    // Config PWM clock, source from 26MHz and divide by 1
    CLOCK_SetClockSrc(PWM_CLOCK_ID, PWM_CLOCK_SOURCE);
    CLOCK_SetClockDiv(PWM_CLOCK_ID, 1);

    TIMER_DriverInit();

    timer_pwm_config_t pwmConfig;
    pwmConfig.pwmFreq_HZ = 38000;
    pwmConfig.srcClock_HZ = GPR_GetClockFreq(PWM_CLOCK_ID);  // 26MHz
    pwmConfig.dutyCyclePercent = PWM_INIT_DUTY_CYCLE_PERCENT;

    TIMER_SetupPwm(PWM_INSTANCE, &pwmConfig);
}
```


#### `start_pwm()` e `stop_pwm()`

Estas são as funções de controle utilizadas para modular o sinal, criando as sequências de pulsos (marcas e espaços) que formam os códigos IR.

  * **`start_pwm(time)`:** Ativa a geração do sinal PWM configurado e, opcionalmente, o mantém ativo por um período `time` em microssegundos.

    ```c
    void start_pwm(uint16_t time)
    {
        TIMER_Start(PWM_INSTANCE);
        //HT_GPIO_WritePin(LED_GPIO_PIN, LED_INSTANCE, LED_ON);  
        if(time > 0) custom_delay_usec(time);
    }
    ```

  * **`stop_pwm(time)`:** Desativa o sinal PWM e, opcionalmente, o mantém desligado por um período `time` em microssegundos.

    ```c
    void stop_pwm(uint16_t time)
    {
        TIMER_Stop(PWM_INSTANCE);
        //HT_GPIO_WritePin(LED_GPIO_PIN, LED_INSTANCE, LED_OFF);  
        if(time > 0) custom_delay_usec(time);
    }
    ```

## HARDWARE<br>

* O hardware do projeto é composto por 3 elementos centrais: a placa HTNB32L, que atua como a unidade de controle e processamento, e o emissor IR, que serve como o atuador para a transmissão do sinal, e uma fonte de alimentação.

<img src="https://github.com/user-attachments/assets/a789da48-3ad9-4445-a13c-61f585a26a58" alt="im1" width="500"> <img src="https://github.com/user-attachments/assets/4bc88a0e-540d-4acb-aedc-43e52d54bbce" alt="im1" width="500"><br>

* A prototipagem final do circuito foi executada em uma placa perfurada, com os componentes permanentemente afixados por solda para assegurar a integridade elétrica e mecânica do conjunto.

<img src="https://github.com/user-attachments/assets/c61b5a0e-e8bc-4afd-8741-af0dad1a9fbf" alt="im1" width="500"><br><br>

## PROBLEMAS ENCONTRADOS

Esta seção documenta os principais desafios encontrados durante o desenvolvimento do projeto. O objetivo é registrar o processo de diagnóstico e as soluções aplicadas, servindo como uma base de conhecimento para manutenções futuras e para outros desenvolvedores que possam enfrentar problemas similares.

#### 1. Instabilidade Elétrica Devido a Mau Contato

* **Sintoma:** O sistema apresentava comportamento errático, incluindo falta de respostas e falhas intermitentes na transmissão de dados. O comportamento não era consistente e dificultava a depuração do software.

* **Causa Raiz:** Após uma análise detalhada do hardware, o problema foi atribuído ao mau contato nos cabos do tipo "jumper" que foram utilizados para a montagem inicial do circuito em uma protoboard. A vibração e o manuseio do protótipo causavam perdas momentâneas de conexão.

* **Solução Implementada:** A solução definitiva foi substituir a montagem temporária por uma permanente e mais confiável. O circuito foi transferido para uma **placa de prototipagem perfurada**, e todas as conexões entre os componentes foram **fixadas com solda**. Esta abordagem eliminou completamente as falhas por mau contato e aumentou significativamente a confiabilidade mecânica e elétrica do protótipo.

#### 2. Queda de Conexão com o Broker MQTT

* **Sintoma:** Observou-se que, após longos períodos de operação ou em caso de instabilidade na rede, a conexão com o broker MQTT era perdida e o dispositivo não conseguia se recuperar de forma autônoma, exigindo uma reinicialização manual.

* **Causa Raiz:** A lógica de conexão inicial do firmware não previa um mecanismo de monitoramento e reconexão automática em caso de falha após a conexão ter sido estabelecida com sucesso uma primeira vez.

* **Solução Implementada:** Foi desenvolvida e integrada uma **rotina de reconexão automática**. Essa lógica, gerenciada por uma tarefa do RTOS, monitora periodicamente o estado da conexão MQTT. Se uma desconexão é detectada, a rotina tenta restabelecer a comunicação com o broker em intervalos progressivos e, uma vez reconectada, realiza novamente a inscrição nos tópicos MQTT necessários, garantindo a resiliência do sistema a falhas na rede.

#### 3. Interferência na Geração de PWM por Tarefas Concorrentes

* **Sintoma:** A geração do sinal PWM, essencial para a modulação do emissor IR, apresentava falhas de temporização e frequência incorreta quando outras tarefas do RTOS estavam em execução, especialmente as que envolviam comunicação ou processamento intensivo.

* **Causa Raiz:** Não detectada.

* **Solução:** A solução temporária foi a não utilização do pwm na mesma placa onde as tasks estão funcionando.