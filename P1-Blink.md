## The Goal

For this, my goal was to make an interactive puzzle or lock using the switches and LED lights. After the last assignment, I mentioned that it would be interesting to create a puzzle using these elements. I wanted it to create a series of switches that would use a combination turn on a light to signal it was correct. It is possible to make it on a larger scale for a more complex combination by just adding more switches. I had thought of this when I had heard about combination locks and seen them used as a form of security or puzzle in games and escape rooms.

![image](https://user-images.githubusercontent.com/55647687/109549506-0efed280-7a9c-11eb-99b9-6de712dc988f.png)

## The Result

The breadboard is set up to where three switches are connected to red LED lights that would indicate if they were switched on or off. Depending on which ones were switched on would result in a single green one lighting up to indicate it was the correct sequence. Using the previous base as a starting point, I added another switch to add more possible combinations and another two LEDs for user interaction. Currently, the code is hardcoded to be a single type of combination but I had intended it to be a random combination on startup and found it would be possible if I had more switches added on. This would also make it so the puzzle is different every time and would give it more replayability to keep it interesting. In creating this, I had only a limited amount of switches but still found it interesting to play around with despite how simple. I would like if instead of only lighting a single green LED it would unlock a box or have a more physical interaction when getting the combination correct. The idea to make this was from the game Minecraft and I saw that players used this for it was a simple and effective way of making a puzzle. It was fun to design this system in real life and get to use the system and it may prove to be fun to place somewhere like on a box to seal the contents like in an escape room.

![image](https://user-images.githubusercontent.com/55647687/109555031-0b227e80-7aa3-11eb-9958-cb4304a2067d.png)


![image](https://user-images.githubusercontent.com/55647687/109550671-98fb6b00-7a9d-11eb-91b4-6ae961d1434b.png)


## Code
```
// constants won't change. They're used here to set pin numbers:
const int buttonPin = 2;     // the number of the pushbutton pin
const int ledPin =  5;      // the number of the LED pin

const int buttonPin2 = 3;     // the number of the pushbutton pin
const int ledPin2 =  7;      // the number of the LED pin

const int buttonPin3 = 4;     // the number of the pushbutton pin
const int ledPin3 =  9;      // the number of the LED 

const int ledPinCorrect =  10;

// variables will change:
int buttonState = 0;         // variable for reading the pushbutton status
int buttonState2 = 0;
int buttonState3 = 0;


void setup() {
  // initialize the LED pin as an output:
  pinMode(ledPin, OUTPUT);
  // initialize the pushbutton pin as an input:
  pinMode(buttonPin, INPUT);

  pinMode(ledPin2, OUTPUT);
  pinMode(buttonPin2, INPUT);

  pinMode(ledPin3, OUTPUT);
  pinMode(buttonPin3, INPUT);

  pinMode(ledPinCorrect, OUTPUT);
}

void loop() {
  // read the state of the pushbutton value:
  buttonState = digitalRead(buttonPin);
  buttonState2 = digitalRead(buttonPin2);
  buttonState3 = digitalRead(buttonPin3);

  if (buttonState == HIGH) {
    // turn LED on:
    digitalWrite(ledPin, HIGH);
    // turn LED off:
    digitalWrite(ledPin, LOW);
  }

  if (buttonState2 == HIGH) {
    digitalWrite(ledPin2, HIGH);
  } 
  else if (buttonState2 == LOW) {
    digitalWrite(ledPin2, LOW);
  }

  if (buttonState3 == HIGH) {
    // turn LED on:
    digitalWrite(ledPin3, HIGH);
  } else if (buttonState3 == LOW){
    // turn LED off:
    digitalWrite(ledPin3, LOW);
  }

  if(buttonState == HIGH && buttonState3 == HIGH && buttonState2 == LOW)
  {
     digitalWrite(ledPinCorrect, HIGH);
  }
  else {
    digitalWrite(ledPinCorrect, LOW);
  }

}
```
## Sources
[https://www.arduino.cc/en/pmwiki.php?n=Reference/Random](https://www.arduino.cc/en/pmwiki.php?n=Reference/Random)

[https://www.youtube.com/watch?v=8wHBSo9N7Kk](https://www.youtube.com/watch?v=8wHBSo9N7Kk)

[https://www.youtube.com/watch?v=BAET0jWxNXA&t=313s](https://www.youtube.com/watch?v=BAET0jWxNXA&t=313s)
