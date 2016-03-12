#My Code

My code builds on top of the preexisting code from the source code page

`
// IRremote: IRrecvDemo - demonstrates receiving IR codes with IRrecv

// An IR detector/demodulator must be connected to the input RECV_PIN
.
// Version 0.1 July, 2009

// Copyright 2009 Ken Shirriff

// http://arcfn.com

//ECE 387 midterm Zak Abner Ir Remote to control blue tooth chip 
include(IRremote.h)

int RECV_PIN = 11;

IRrecv irrecv(RECV_PIN);

decode_results results;
###added
//output pins

int next=6;

int prev=4;

int play_pause=5;

int vol_up=7;

int vol_down=3;

void setup()

{

  Serial.begin(9600);

  irrecv.enableIRIn(); // Start the receiver

###added
  // pin modes

  pinMode(next,OUTPUT);

  pinMode(prev,OUTPUT);

  pinMode(play_pause,OUTPUT);

  pinMode(vol_up,OUTPUT);

  pinMode(vol_down,OUTPUT);

}

void loop() {

  if (irrecv.decode(&results)) {

    Serial.println(results.value, HEX);

    irrecv.resume(); // Receive the next value
    
  }

  delay(100);
###added
// added code

digitalWrite(next,HIGH);

digitalWrite(prev,HIGH);

digitalWrite(play_pause,HIGH);

digitalWrite(vol_up,HIGH);

digitalWrite(vol_down,HIGH);

  if(results.value=0xFF629D){
   
    digitalWrite(next,LOW);
  }
  else if(results.value=0xFFA857){

    digitalWrite(prev,LOW);
  }
  else if(results.value=0xFF02FD){

    digitalWrite(play_pause,LOW);
  }
  else if(results.value=0xFFC23D){

    digitalWrite(vol_up,LOW);
  }
  else if(results.value=0xFF22DD){

    digitalWrite(vol_down,LOW);
  }
  else{

    Serial.println("wrong button");
  }
}
` 