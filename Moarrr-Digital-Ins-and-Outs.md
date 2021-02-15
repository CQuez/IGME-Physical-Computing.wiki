![20210215_134129](https://user-images.githubusercontent.com/55647687/107984435-ee138900-6f95-11eb-939f-f9a4ac2e7087.jpg)

## The Goal

When making this, I mainly wanted to try out getting familiar with using the various wires and switches. This would be a test to see if I can replicate what we had done in class on my own second LED but also include playing with my code. I wanted to see how the timing/staging of commands would work and found it similar to many software focused programs. I also found that not only does one have to look for bugs in the code, but also for mistakes on the breadboard!

## The Result

![ProjGif](https://user-images.githubusercontent.com/55647687/107984449-f370d380-6f95-11eb-9b6e-3592e2b468cb.gif)

In the setup image above, I had mirrored the LED build to the other half of the board. The Audrino activates the LEDs via the two switches. Each switch operates its own independent LED which I had coded to alternate blinking or remain on (as seen in the top image). I had found it interesting that both switches can be dependant on each other through code. This gives me the idea of making a switch or button-based puzzle that requires certain switches or buttons to be pressed at a certain time. This could lead to a pattern lighting up or sounds being played. Slight problems I encountered had related to wiring placement and connections on the breadboard. By misplacing or having a loose connection lead me to have unexpected results that Audrino didn't detect. The LED would continue to be lit and I would assume it to be the code. I had reviewed my code until I noticed my resister was a row off from the switch. When corrected, everything had gone as expected.

### The Code 
```
// constants won't change. They're used here to set pin numbers:
const int buttonPin = 2;     // the number of the pushbutton pin
const int ledPin =  5;      // the number of the LED pin

const int buttonPin2 = 3;     // the number of the pushbutton pin
const int ledPin2 =  7;      // the number of the LED pin

// variables will change:
int buttonState = 0;         // variable for reading the pushbutton status
int buttonState2 = 0;

void setup() {
  // initialize the LED pin as an output:
  pinMode(ledPin, OUTPUT);
  // initialize the pushbutton pin as an input:
  pinMode(buttonPin, INPUT);

  pinMode(ledPin2, OUTPUT);
  pinMode(buttonPin2, INPUT);
}

void loop() {
  // read the state of the pushbutton value:
  buttonState = digitalRead(buttonPin);
  buttonState2 = digitalRead(buttonPin2);

  if (buttonState == HIGH) {
    // turn LED on:
    digitalWrite(ledPin, HIGH);
    delay(1000);
    digitalWrite(ledPin, LOW);
    delay(1000);
  } else if (buttonState == LOW){
    // turn LED off:
    digitalWrite(ledPin, HIGH);
  }

  if (buttonState2 == HIGH) {
    digitalWrite(ledPin2, HIGH);
    delay(1000);
    digitalWrite(ledPin2, LOW);
    delay(1000);
  } 
  else if (buttonState2 == LOW) {
    
    digitalWrite(ledPin2, HIGH);
  }
}
```