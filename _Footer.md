//PINÇA://


// C++ code
//

//pinça
#define motorE 5
#define motorF 6

//botoes
#define botao1 10
#define botao2 9
#define botao3 8

void setup()
{
  //pinça
  pinMode(motorE,OUTPUT);
  pinMode(motorF,OUTPUT);
  
  //botoes
  pinMode(botao1,INPUT);
  pinMode(botao2,INPUT);
  pinMode(botao3,INPUT);
}

void loop()
{
  if(digitalRead(botao1)){
    analogWrite(motorE,127);
    digitalWrite(motorF,LOW);
    delay(1000);
    analogWrite(motorE,0);
    digitalWrite(motorF,LOW);
  }
  
  if(digitalRead(botao2)){
    analogWrite(motorE,127);
    digitalWrite(motorF,HIGH);
    delay(1000);
    analogWrite(motorE,0);
    digitalWrite(motorF,LOW);
  }
  
  if(digitalRead(botao3)){
    digitalWrite(motorF,LOW);
  }
  
}