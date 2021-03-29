
## The Goal


My goal to create an interactive experience is by creating an instrument using the mic to detect breath and a speaker as the output. I wanted to simulate the experience of playing a wind-based instrument without the costs of an actual one. When playing an instrument, it inspires a calm feeling and allows a person to enter a peaceful state. Many don't have a chance to play one so I thought it would be interesting to create an electronic one. While not the best sounding, It was fun to play and practice breath control!

![image](https://user-images.githubusercontent.com/55647687/112857538-f378ee80-907e-11eb-89cf-611701297e55.png)

## The Build

![image](https://user-images.githubusercontent.com/55647687/112858029-79953500-907f-11eb-9ac3-78406b9a3729.png)

The components of this are a microphone, speaker, resistor, and a button. These few components would allow the user to play and stop their instrument as well as being easy to obtain. The microphone would detect the sound of the user blowing on it and respond with the speaker playing a tune. As the microphone picks up more sound, it would produce a tune equal in frequency. During the build, the hardest piece to acquire was the speaker and was obtained through rummaging through old parts. I had obtained one from my car and wanted to be sure that the power draw wouldn't damage the Audrino. Many are available to purchase but the hunt for my own was interesting. 

## The Result

https://youtu.be/9BUxGaTkpTo

In creating my own instrument there are several details I would like to change but may need to change the parts used. The microphone needs to be sensitive to hear for the user's breath but as a result, picks up other small noises. This made it sensitive to the location it was used in especially in a loud environment. I had also noticed that the microphone would cut out after receiving too much input resulting in a high tone dropping to zero and then jumping back. To combat this was to have that tone play until it was changed or the button was pressed to silence the speaker. Other than this, it is a wind-based electronic instrument and still has room for improvement! One idea I wanted to do was to have the frequency that plays equal to an actual note rather than the raw input of the user. This would have it easier to play and sound cleaner in the end. 

## References
* https://www.youtube.com/watch?v=W5AApP9P-b0
* https://www.arduino.cc/reference/en/language/functions/math/map/
* https://www.arduino.cc/en/Tutorial/BuiltInExamples/tonePitchFollower

## Code
```
const int mic = A7;
const int buttonPin = 3;
const int speakerpin = A4;
const int threshold = 100;  // threshold value to decide when the detected sound is a knock or not

int buttonState = 0;

void setup() {
  // put your setup code here, to run once:

  pinMode(buttonPin, INPUT);
  pinMode(A4, OUTPUT);
  Serial.begin(9600);
}

void loop() {
  buttonState = digitalRead(buttonPin);
  
  //find a range of the microphones input
  int thisPitch = map(analogRead(mic),  0, 1023, 0, 255);
  
  Serial.print("mic "); //prefix
  Serial.println(thisPitch);

  //Stop the speaker if still playing
  if (buttonState == HIGH)
  {
    noTone(speakerpin);
  }
  else
  {
    //Otherwise play a tune only if the mic is picking up significant sound
    if (thisPitch > 50)
    {
      tone(speakerpin, (thisPitch* 10));
    }
    
    delay(1);
    
  }

}
```