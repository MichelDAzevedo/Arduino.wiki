#include <SPI.h>
#include <String.h>
#include <Ethernet.h>
#include <DHT.h>
#include <IRremote.h>
#define DHPIN A1
#define DHTYPE DHT11
DHT dht(DHPIN, DHTYPE);

EthernetServer server(8090); // Porta de serviço

IRsend irsend;

int porta2 = 2;
int porta3 = 3;
int porta4 = 4;
int porta5 = 5;
int porta6 = 6;
int porta7 = 7;
int porta8 = 8;
// int porta9 = 9; destinado para o LED InfraRed
int porta10 = 10;
int porta11 = 11;
int porta12 = 12;
int porta13 = 13;
int porta14 = 14;
int porta15 = 15;
int porta16 = 16;
int porta17 = 17;
int porta18 = 18;
int porta19 = 19;
int porta20 = 20;
int porta21 = 21;
int porta22 = 22;
int porta23 = 23;
int porta24 = 24;
int porta25 = 25;
int porta26 = 26;
int porta27 = 27;
int porta28 = 28;
int porta29 = 29;
int porta30 = 30;
int porta31 = 31;
int porta32 = 32;



char c[10];


void setup() {

  pinMode(porta2, OUTPUT);
  pinMode(porta3, OUTPUT);
  pinMode(porta4, OUTPUT);
  pinMode(porta5, OUTPUT);
  pinMode(porta6, OUTPUT);
  pinMode(porta7, OUTPUT);
  pinMode(porta8, OUTPUT);
//  pinMode(porta9, OUTPUT); // DESTINADO AO INFRARED
  
  pinMode(porta10, OUTPUT);
  pinMode(porta11, OUTPUT);
  pinMode(porta12, OUTPUT);
  pinMode(porta13, OUTPUT);
  pinMode(porta14, OUTPUT);
  pinMode(porta15, OUTPUT);
  pinMode(porta16, OUTPUT);
  pinMode(porta17, OUTPUT);
  pinMode(porta18, OUTPUT);
  pinMode(porta19, OUTPUT);
  pinMode(porta20, OUTPUT);
  pinMode(porta21, OUTPUT);
  pinMode(porta22, OUTPUT);
  pinMode(porta23, OUTPUT);
  pinMode(porta24, OUTPUT);
  pinMode(porta25, OUTPUT);
  pinMode(porta26, OUTPUT);
  pinMode(porta27, OUTPUT);
  pinMode(porta28, OUTPUT);
  pinMode(porta29, OUTPUT);
  pinMode(porta30, OUTPUT);
  pinMode(porta31, OUTPUT);
  pinMode(porta32, OUTPUT);
  

byte mac[] = {
  0xDE, 0xAD, 0xBE, 0xEF, 0xFE, 0xED
};

IPAddress ip(169, 254, 141, 130);
IPAddress myDns(169, 254, 141, 1);
IPAddress gateway(169, 254, 141, 1);

/*IPAddress ip(192, 168, 1, 17);  //AP FABI
IPAddress myDns(192,168,1, 1);
IPAddress gateway(192, 168, 1, 1);*/
IPAddress subnet(255, 255, 255, 0);
Ethernet.begin(mac, ip, myDns, gateway, subnet);

  dht.begin();
//  Ethernet.begin(mac, ip);
    server.begin();
  Serial.begin(9600);
  
}

void loop() {
  EthernetClient client = server.available();
//delay(2000);
  
  if (client) {
    while (client.connected()) {
        
      if (client.available() > 0) {
                   
   //     if (c != '\n') {
            
          c[0] = client.read();
          c[1] = client.read();
          Serial.println(c[0]);
         Serial.println(c[1]);

          
            if(c[0] == 't' && c[1] == 'p'){ // verificando temperatura
           delay(1000);
             // A leitura da temperatura e umidade pode levar 250ms!
            // O atraso do sensor pode chegar a 2 segundos.
             float e = dht.readTemperature();
            // testa se retorno é valido, caso contrário algo está errado.
         if (isnan(e)){
           server.write('0');
         }else{
           server.write(e); // retorna temperatura para o servidor
           Serial.print("Temperatura: ");
           Serial.print(e);
           Serial.println(" *C");


            }
            }
            
            if(c[0] == 'h' && c[1] == 'p'){ // verificando somente umidade
              delay(1000);
             // A leitura da temperatura e umidade pode levar 250ms!
            // O atraso do sensor pode chegar a 2 segundos.
             float h = dht.readHumidity();
            // testa se retorno é valido, caso contrário algo está errado.
         if (isnan(h)){
           server.write('0');
         }else{
         
           Serial.print("Umidade: ");
           Serial.print(h);
           Serial.print(" %t");
           server.write(h); // retorna umidade para o servidor
         }

 }
 /*
   else if (c[0] == 'd' && c[1] == 'a'){
   //DESLIGAR AR
   Serial.println("DESLIGAR AR");
        int khz = 38; // 38kHz carrier frequency for the NEC protocol
        unsigned int irSignal[] = {4356, 4352, 552, 1588, 552, 548, 544, 1588, 580, 1560, 548, 548, 572, 524, 548, 1588, 548, 552, 544, 548, 548, 1588, 548, 552, 544, 548, 548, 1588, 572, 1564, 552, 548, 548, 1584, 552, 548, 548, 1588, 548, 1588, 552, 1584, 552, 1588, 552, 548, 544, 1592, 548, 1588, 548, 1588, 552, 548, 548, 548, 544, 552, 544, 552, 544, 1588, 552, 548, 544, 552, 544, 1588, 576, 1560, 552, 1588, 548, 552, 544, 552, 544, 552, 544, 552, 540, 552, 544, 552, 544, 552, 540, 552, 544, 1588, 548, 1592, 548, 1588, 552, 1588, 548, 1588, 552, 5212, 4356, 4352, 548, 1592, 544, 556, 544, 1588, 548, 1588, 548, 552, 544, 552, 544, 1588, 548, 556, 540, 552, 544, 1588, 552, 548, 544, 552, 544, 1588, 528, 1612, 524, 576, 544, 1588, 548, 552, 544, 1588, 548, 1592, 548, 1588, 548, 1592, 524, 576, 520, 1612, 552, 1584, 552, 1588, 524, 576, 520, 576, 520, 576, 540, 556, 516, 1612, 528, 576, 544, 552, 540, 1588, 528, 1612, 528, 1612, 524, 576, 520, 576, 520, 572, 520, 576, 544, 552, 520, 576, 520, 576, 516, 576, 520, 1612, 528, 1608, 528, 1612, 524, 1616, 548, 1588, 528}; //AnalysIR Batch Export (IRremote) - RAW
  
        irsend.sendRaw(irSignal, sizeof(irSignal) / sizeof(irSignal[0]), khz); //Note the approach used to automatically calculate the size of the array.
   
      }
      else if (c[0] == 'l' && c[1] == 'f'){
        //LIGAR AR NA TEMPERATURA 17 °C
        int khz = 38; // 38kHz carrier frequency for the NEC protocol
        unsigned int irSignal[] = {4328, 4380, 520, 1616, 520, 576, 496, 1644, 516, 1620, 520, 576, 520, 576, 520, 1616, 520, 576, 520, 576, 516, 1620, 520, 576, 520, 576, 520, 1616, 520, 1616, 520, 576, 520, 1620, 520, 572, 520, 576, 520, 576, 520, 1616, 520, 1620, 516, 1620, 520, 1616, 524, 1616, 520, 1616, 520, 1620, 520, 1620, 516, 576, 520, 576, 520, 576, 516, 576, 520, 576, 520, 576, 516, 576, 524, 572, 520, 576, 520, 1620, 520, 572, 520, 576, 520, 576, 516, 1620, 520, 1620, 516, 1620, 520, 1616, 520, 576, 520, 1620, 516, 1620, 520, 1620, 516, 5244, 4324, 4384, 520, 1616, 520, 576, 520, 1616, 520, 1620, 520, 572, 520, 576, 520, 1620, 516, 576, 520, 576, 520, 1620, 520, 572, 520, 576, 520, 1620, 520, 1616, 520, 576, 520, 1616, 520, 576, 520, 576, 520, 576, 492, 1644, 520, 1616, 520, 1620, 520, 1616, 520, 1620, 520, 1616, 520, 1620, 516, 1620, 520, 576, 520, 572, 524, 572, 496, 600, 492, 604, 520, 572, 520, 576, 520, 576, 520, 572, 508, 1632, 520, 576, 516, 580, 516, 576, 520, 1620, 520, 1616, 520, 1620, 516, 1620, 520, 576, 516, 1620, 520, 1620, 520, 1616, 520}; //AnalysIR Batch Export (IRremote) - RAW
  
        irsend.sendRaw(irSignal, sizeof(irSignal) / sizeof(irSignal[0]), khz); //Note the approach used to automatically calculate the size of the array.
        
      }
      else if (c[0] == 'l' & c[1] == 'q'){
        //LIGAR AR NA TEMPERATURA 30 °C
        int khz = 38; // 38kHz carrier frequency for the NEC protocol
        unsigned int irSignal[] = {4392, 4316, 588, 1552, 584, 512, 584, 1552, 584, 1552, 588, 512, 584, 508, 584, 1552, 588, 512, 584, 508, 584, 1552, 588, 512, 580, 512, 584, 1552, 588, 1552, 584, 512, 584, 1552, 584, 512, 584, 512, 584, 512, 580, 1552, 588, 1556, 580, 1580, 560, 1552, 584, 1552, 588, 1548, 588, 1552, 588, 1548, 588, 512, 584, 512, 584, 512, 580, 512, 584, 512, 584, 1548, 588, 512, 584, 1552, 584, 1584, 556, 1552, 588, 512, 580, 512, 584, 512, 584, 512, 580, 1552, 588, 512, 584, 512, 580, 512, 584, 1552, 584, 1584, 556, 1552, 584, 5180, 4388, 4316, 588, 1552, 584, 512, 584, 1552, 584, 1556, 584, 512, 584, 512, 584, 1548, 588, 512, 584, 512, 584, 1548, 588, 512, 584, 512, 580, 1552, 588, 1552, 584, 512, 584, 1552, 584, 516, 580, 512, 584, 512, 584, 1548, 588, 1552, 588, 1548, 588, 1552, 588, 1552, 584, 1580, 556, 1584, 556, 1552, 584, 516, 580, 512, 584, 512, 584, 512, 580, 512, 584, 1552, 584, 516, 580, 1552, 588, 1548, 588, 1552, 588, 512, 580, 516, 580, 512, 584, 512, 584, 1552, 588, 508, 584, 512, 584, 512, 580, 1552, 588, 1552, 584, 1552, 588}; //AnalysIR Batch Export (IRremote) - RAW
  
        irsend.sendRaw(irSignal, sizeof(irSignal) / sizeof(irSignal[0]), khz); //Note the approach used to automatically calculate the size of the array.
        
      }
      */
            else if(c[0] == 'd' && c[1] == '2'){
            digitalWrite(porta2, LOW);
           }
           else if(c[0] == 'd' && c[1] == '3'){
            digitalWrite(porta3, LOW);
           }

            else if(c[0] == 'd' && c[1] == '4'){
              digitalWrite(porta4, LOW);
            }

            else if(c[0] == 'd' && c[1] == '5'){
              digitalWrite(porta5, LOW);
            }

            else if(c[0] == 'd' && c[1] == '6'){
              digitalWrite(porta6, LOW);
            }
            else if(c[0] == 'd' && c[1] == '7'){
              digitalWrite(porta7, LOW);
            }

            else if(c[0] == 'd' && c[1] == '8'){
              digitalWrite(porta8, LOW);
            }

            else if(c[0] == 'd' && c[1] == '10'){
              digitalWrite(porta10, LOW);
              
            }
              else if(c[0] == 'd' && c[1] == '11'){
              digitalWrite(porta11, LOW);
            }
                        else if(c[0] == 'd' && c[1] == '12'){
              digitalWrite(porta12, LOW);
            }
                        else if(c[0] == 'd' && c[1] == '13'){
              digitalWrite(porta13, LOW);
            }
                        else if(c[0] == 'd' && c[1] == '14'){
              digitalWrite(porta14, LOW);
            }
                        else if(c[0] == 'd' && c[1] == '15'){
              digitalWrite(porta15, LOW);
            }
                        else if(c[0] == 'd' && c[1] == '16'){
              digitalWrite(porta16, LOW);
            }
                        else if(c[0] == 'd' && c[1] == '17'){
              digitalWrite(porta17, LOW);
            }
                        else if(c[0] == 'd' && c[1] == '18'){
              digitalWrite(porta18, LOW);
            }
                        else if(c[0] == 'd' && c[1] == '19'){
              digitalWrite(porta19, LOW);
            }
                        else if(c[0] == 'd' && c[1] == '20'){
              digitalWrite(porta20, LOW);
            }
                        else if(c[0] == 'd' && c[1] == '21'){
              digitalWrite(porta21, LOW);
            }
                        else if(c[0] == 'd' && c[1] == '22'){
              digitalWrite(porta22, LOW);
            }
                        else if(c[0] == 'd' && c[1] == '23'){
              digitalWrite(porta23, LOW);
            }
                        else if(c[0] == 'd' && c[1] == '24'){
              digitalWrite(porta24, LOW);
            }
            
        else if(c[0] == 'd' && c[1] == '25'){
              digitalWrite(porta25, LOW);
            }
            else if(c[0] == 'd' && c[1] == '26'){
              digitalWrite(porta26, LOW);
            }
            else if(c[0] == 'd' && c[1] == '27'){
              digitalWrite(porta27, LOW);
            }
            else if(c[0] == 'd' && c[1] == '28'){
              digitalWrite(porta28, LOW);
            }
            else if(c[0] == 'd' && c[1] == '29'){
              digitalWrite(porta29, LOW);
            }
            else if(c[0] == 'd' && c[1] == '30'){
              digitalWrite(porta30, LOW);
            }
            else if(c[0] == 'd' && c[1] == '31'){
              digitalWrite(porta30, LOW);
            }
            else if(c[0] == 'd' && c[1] == '32'){
              digitalWrite(porta30, LOW);
            }
            
    



            
                          else if(c[0] == 'l' && c[1] == '2'){
                            digitalWrite(porta2, HIGH);
                          }
                          else if(c[0] == 'l' && c[1] == '3'){
                            digitalWrite(porta3, HIGH);
                          }
                                          else if(c[0] == 'l' && c[1] == '4'){
                                               digitalWrite(porta4, HIGH);
                                               }

                                                      else if(c[0] == 'l' && c[1] == '5'){
                                                         digitalWrite(porta5, HIGH);
                                                       }

                                                               else if(c[0] == 'l' && c[1] == '6'){
                                                                  digitalWrite(porta6, HIGH);
                                                                 }
                                                                        else if(c[0] == 'l' && c[1] == '7'){
                                                                          digitalWrite(porta7, HIGH);
                                                                          }
  
                                                                                  else if(c[0] == 'l' && c[1] == '8'){
                                                                                    digitalWrite(porta8, HIGH);
                                                                                       }
                                                                                               else if(c[0] == 'd' && c[1] == '10'){
              digitalWrite(porta10, HIGH);
              
            }
              else if(c[0] == 'd' && c[1] == '11'){
              digitalWrite(porta11, HIGH);
            }
                        else if(c[0] == 'd' && c[1] == '12'){
              digitalWrite(porta12, HIGH);
            }
                        else if(c[0] == 'd' && c[1] == '13'){
              digitalWrite(porta13, HIGH);
            }
                        else if(c[0] == 'd' && c[1] == '14'){
              digitalWrite(porta14, HIGH);
            }
                        else if(c[0] == 'd' && c[1] == '15'){
              digitalWrite(porta15, HIGH);
            }
                        else if(c[0] == 'd' && c[1] == '16'){
              digitalWrite(porta16, HIGH);
            }
                        else if(c[0] == 'd' && c[1] == '17'){
              digitalWrite(porta17, HIGH);
            }
                        else if(c[0] == 'd' && c[1] == '18'){
              digitalWrite(porta18, HIGH);
            }
                        else if(c[0] == 'd' && c[1] == '19'){
              digitalWrite(porta19, HIGH);
            }
                        else if(c[0] == 'd' && c[1] == '20'){
              digitalWrite(porta20, HIGH);
            }
                        else if(c[0] == 'd' && c[1] == '21'){
              digitalWrite(porta21, HIGH);
            }
                        else if(c[0] == 'd' && c[1] == '22'){
              digitalWrite(porta22, HIGH);
            }
                        else if(c[0] == 'd' && c[1] == '23'){
              digitalWrite(porta23, HIGH);
            }
                        else if(c[0] == 'd' && c[1] == '24'){
              digitalWrite(porta24, HIGH);
            }
            
        else if(c[0] == 'd' && c[1] == '25'){
              digitalWrite(porta25, HIGH);
            }
            else if(c[0] == 'd' && c[1] == '26'){
              digitalWrite(porta26, HIGH);
            }
            else if(c[0] == 'd' && c[1] == '27'){
              digitalWrite(porta27, HIGH);
            }
            else if(c[0] == 'd' && c[1] == '28'){
              digitalWrite(porta28, HIGH);
            }
            else if(c[0] == 'd' && c[1] == '29'){
              digitalWrite(porta29, HIGH);
            }
            else if(c[0] == 'd' && c[1] == '30'){
              digitalWrite(porta30, HIGH);
            }
            else if(c[0] == 'd' && c[1] == '31'){
              digitalWrite(porta30, HIGH);
            }
            else if(c[0] == 'd' && c[1] == '32'){
              digitalWrite(porta30, HIGH);
            }                                                                                           


     
      }

    }

  }
}

