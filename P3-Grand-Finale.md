## The Goal

My goal, deviating from my original plan, was to make an interactive plant pot to have a way to tell if a plant was doing well or not. The idea continued on to allow the plant to talk to the user with a voice of its own and request what it needed. Sensors for water and light would look for values specific to the plant and by a press of a button, the plant would tell you what it needs. While in quarantine, we often want someone to talk with so I had thought that having an interactive plant would help with that. In a way, we ourselves are similar to a potted plant during this pandemic. Held in one place and always hungry!

## The Build
While working on a shoebox to house the wires, I noticed that the plant had looked familiar and came to the realization that it had looked similar to the one from _WALL-E_. From there, I than decided to make one of my own an am quite happy with the results.

![image](https://user-images.githubusercontent.com/55647687/117640014-8e6ee900-b152-11eb-8041-abe00763aaea.png)

Using an old boot, it would serve as the housing for the breadboard and Arduino. I was able to make holes in the side to have the LED indicators poke through and have the Moisture sensor and Light Sensor come out the top. These would act as a rating for how the plant is doing, with red as not so well, blue as ok, and green as very well. Near the heel is a button that when pressed will have the Arduino tell another application to compare conditions and play the wav file according to the plant. I had used Processing to do this from how it seemed to be the most compatible to play audio files. Once pressed, the plant would appear to be talking via the computer and review its status. I originally wanted a speaker on the front of the shoe to play the audio but the limitations of the Arduino Nano had prevented that. A way around seemed to be using an SSD card and reader but those were unavailable to me at the time. Otherwise, no major issues had come up and I had been able to further explore the use of Arduino's libraries and fellow applications. Looking at what was available module wise, led me to think that it would be interesting to use these other modules not apart of our kits for future projects of my own, this being the SSD card reader.

![image](https://user-images.githubusercontent.com/55647687/117638566-f7556180-b150-11eb-82e1-9c0f7d34cc67.png)
![image](https://user-images.githubusercontent.com/55647687/117639214-ad20b000-b151-11eb-9922-4431c3b9b542.png)

## The Result
[Worst Condtions](https://youtu.be/H2eVlPfG7h4)

[Mediocre Conditions](https://youtu.be/caTjYdj9VU0)

[Perfect Living Conditions](https://youtu.be/IiX5l5Ex85w)

I feel that it had come out quite well and mostly what I had wanted. Aside from the onboard speaker, the plant is able to talk and request what it needs based on the sensor's readings. The light sensor is set to find what is considered optimal for growth, and water sensor to find the perfect balance between too much and too little water. The plant has varying ranges for this and can tell the user to add more or a less water.

![image](https://user-images.githubusercontent.com/55647687/117644692-bf9de800-b157-11eb-84f7-d1d6049230b3.png)

## References
* https://wiki.dfrobot.com/DFRobot_Ambient_Light_Sensor_SKU_DFR0026
* https://wiki.dfrobot.com/Digital_White_LED_Light_Module__SKU__DFR0021_
* https://wiki.dfrobot.com/Moisture_Sensor__SKU_SEN0114_
* https://forum.arduino.cc/t/classnotfoundexception-processing-serial-serial/49222
* https://www.cs.carleton.edu/faculty/dmusicant/cs102s18/pages/page380839.html

## Code
### Processing
```
import processing.serial.*;
import ddf.minim.*;
 
Serial myPort;
Minim minim;
AudioPlayer dry;
AudioPlayer drowned;
AudioPlayer dark;
AudioPlayer notBrightE;
AudioPlayer notWetE;
AudioPlayer ALTW;
AudioPlayer DGB;
AudioPlayer DGW;

byte Dry = 1;
byte Drowned = 2;
byte Dark = 3;
byte NotBrightEnough = 4;
byte NotWetEnough = 5;
byte AlittleTooWet = 6;
byte DoingGoodLight = 7;
byte DoingGoodWater = 8;
 
void setup()
{
  myPort = new Serial(this, "COM5", 9600);
  minim = new Minim(this);
 
  // play files based on reading
  dry = minim.loadFile("dry.wav");
  drowned = minim.loadFile("drowning.wav");
  notWetE = minim.loadFile("notwetenough.wav");
  ALTW = minim.loadFile("altw.wav");
  DGW = minim.loadFile("perfectwater.wav");
  
  dark = minim.loadFile("dark.wav");
  notBrightE = minim.loadFile("notbrightenough.wav");
  DGB = minim.loadFile("perfectlight.wav");
  
}
 
void draw() {
  while (myPort.available() > 0) {
    int inByte = myPort.read();
    if (inByte == Dry) {
      dry.rewind();
      dry.play();
    }
    if (inByte == Drowned) {
      drowned.rewind();
      drowned.play();
    }
    if (inByte == Dark) {
      dark.rewind();
      dark.play();
    }
    if (inByte == NotBrightEnough) {
      notBrightE.rewind();
      notBrightE.play();
    }
    if (inByte == NotWetEnough) {
      notWetE.rewind();
      notWetE.play();
    }
    if (inByte == AlittleTooWet) {
      ALTW.rewind();
      ALTW.play();
    }
    if (inByte == DoingGoodLight) {
      DGB.rewind();
      DGB.play();
    }
    if (inByte == DoingGoodWater) {
      DGW.rewind();
      DGW.play();
    }
  }
}
```
### Arduino
```
// constants won't change. They're used here to set pin numbers:
const int redLight = 3;
const int blueLight = 2;
const int greenLight = 4;

const int buttonPin = 5;     // the number of the pushbutton pin

const int moistSens = A7;
const int lightSens = A6;

const int speaker = 5; 

int buttonState = 0;
int moistLevel;
int lightLevel;

// variables will change:
int rating = 0;         // variables for reading the sensors
int lightRating;
int moistRating ;

byte Dry = 1;
byte Drowned = 2;
byte Dark = 3;
byte NotBrightEnough = 4;
byte NotWetEnough = 5;
byte AlittleTooWet = 6;
byte DoingGoodLight = 7;
byte DoingGoodWater = 8;

void setup() {
  // initialize the LED pins as outputs:
  pinMode(redLight, OUTPUT);
  pinMode(greenLight, OUTPUT);
  pinMode(blueLight, OUTPUT);
  pinMode(speaker, OUTPUT);
  
  // initialize the sensors as inputs:
  pinMode(moistSens, INPUT);
  pinMode(lightSens, INPUT);
  pinMode(buttonPin, INPUT);
  
  Serial.begin(9600);
}

void loop() {
  // read the state of the pushbutton value:
  buttonState = digitalRead(buttonPin);
  moistLevel = analogRead(moistSens);
  lightLevel = analogRead(lightSens);
  
  
  // Check for Light and compare ranges
  if(lightLevel <= 300)
  {
    lightRating = 1;
  }
  else if(lightLevel > 300 && lightLevel <= 500)
  {
    lightRating = 2;
  }
  else
  {
    lightRating = 3;
  }
  
  // Check for Moisture and compare ranges
  if(moistLevel <= 300) 
  {
    moistRating = -1;
  }
  else if (moistLevel >= 700)
  {
    moistRating = 1;
  }
  else if(moistLevel > 300 && moistLevel <= 400)
  {
    moistRating = -2;
  }
  else if(moistLevel > 600 && moistLevel < 700)
  {
    moistRating = 2;
  }
  else
  {
    moistRating = 3;
  }
  
  //Add them together and calculate a rating
  rating = abs(moistRating) + lightRating;
  
  if(rating == 2)
  {
    digitalWrite(redLight, HIGH);
    digitalWrite(blueLight, LOW);
    digitalWrite(greenLight, LOW);
  }
  else if (rating == 6)
  {
    digitalWrite(redLight, LOW);
    digitalWrite(blueLight, LOW);
    digitalWrite(greenLight, HIGH);
  }
  else
  {
    digitalWrite(redLight, LOW);
    digitalWrite(blueLight, HIGH);
    digitalWrite(greenLight, LOW);
  }
  
   if(buttonState == HIGH)
  {
    
    //Serial.print("The rating");
    //Serial.println(rating);
    //Serial.print("The moisture");
    //Serial.println(moistLevel);
    //Serial.println(moistRating);
    //Serial.print("The Lighting");
    //Serial.println(lightLevel);
    //Serial.println(lightRating);
    
    
    if(lightRating == 1)
    {
      //Tell them its bad light
      Serial.print("bad light!");
      Serial.write(Dark);
      
      delay(3000); //Duration TBD
    }
    else if(lightRating == 2)
    {
      //Tell them its ok light
      Serial.print("OK light!");
      Serial.write(NotBrightEnough);
      
      delay(6000); //Duration TBD
    }
    else
    {
      //Tell them its good
      Serial.write(DoingGoodLight);
      delay(3000); //Duration TBD
    }
    
    
    if(moistRating == -1)
    {
      //Dry
      Serial.print("No Water!");
      Serial.write(Dry);
    }
    else if(moistRating == 1)
    {
      //Drowning
      Serial.print("Too Much Water!");
      Serial.write(Drowned);
    }
    else if(moistRating == -2)
    {
      //Could use more
      Serial.write(NotWetEnough);
    }
    else if(moistRating == 2)
    {
      //I need a little less
      Serial.write(AlittleTooWet);
    }
    else
    {
      //water is within range
      Serial.write(DoingGoodWater);
    }
    
  }
  
}
```
