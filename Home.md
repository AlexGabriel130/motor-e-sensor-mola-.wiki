//BLOCO://


// C++ code
//


//Motor 1//
#define motorA 5
#define motorB 6

//Motor 2//
#define motorC 9
#define motorD 10

//botoes//
#define botao1 8
#define botao2 7
#define botao3 4

//LEDs//
#define led1 1
#define led2 0


void setup()
{
  //Motor 1//
  pinMode(motorA,OUTPUT);
  pinMode(motorB,OUTPUT);
  
  //Motor 2//
  pinMode(motorC,OUTPUT);
  pinMode(motorD,OUTPUT);
  
  //botoes//
  pinMode(botao1,INPUT);
  pinMode(botao2,INPUT);
  pinMode(botao3,INPUT);
  
  //LEDs//
  pinMode(led1,OUTPUT);
  pinMode(led2,OUTPUT);
  
}

void loop()
{
  if(digitalRead(botao1)){
    //sentido horario//

    //Motor 1//
    analogWrite(motorA, 127);
    digitalWrite(motorB, LOW);

    //Motor 2//
    analogWrite(motorC, 127);
    digitalWrite(motorD, HIGH);
    
    //LED verde//
    digitalWrite(led1,LOW);
    digitalWrite(led2,HIGH);
  }
  
  
  if(digitalRead(botao2)){
    //sentido anti-horario//

    //Motor 1//
    analogWrite(motorA,127);
    digitalWrite(motorB,HIGH);
  
    //Motor 2//
    analogWrite(motorC,127);
    digitalWrite(motorD,LOW);
    
    //LED verde//
    digitalWrite(led1,LOW);
    digitalWrite(led2,HIGH);
  }
  
  
  if(digitalRead(botao3)){
    //Parar os motores//

    //Motor 1//
    analogWrite(motorA,0);
    digitalWrite(motorB,LOW);
  
    //Motor 2//
    analogWrite(motorC,0);
    digitalWrite(motorD,LOW);
    
    //LED vermelho//
    digitalWrite(led1,HIGH);
    digitalWrite(led2,LOW);
  }
  
}


----------------------------------------------------------------

//PINÇA://


// C++ code
//

//pinça//
#define motorE 5
#define motorF 6

//botoes//
#define botao1 10
#define botao2 9
#define botao3 8

void setup()
{
  //pinça//
  pinMode(motorE,OUTPUT);
  pinMode(motorF,OUTPUT);
  
  //botoes//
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
