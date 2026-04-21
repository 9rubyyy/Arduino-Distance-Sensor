# Arduino-Distance-Sensor

## Overview ##

This Arduino-based program measures the distance between an object and an ultrasonic sensor, then detects the distance and triggers visual and audio alerts when any object approaches.


## Project Features ## 

- Accurate distance detection: using ultrasonic sensor (HC-SR04) .
- Instant alerts: activates a buzzer and LED when an object crosses a set threshold .
- Data monitoring: displays the measured distance directly on the Serial Monitor .
- Easy adjustment: allows simple software-based changes to distance sensitivity .


## Hardware ##

- Arduino Uno
- Ultrasonic sensor (HC-SR04)
- Passive buzzer
- Resistor 220ohm
- Jumper wires
- Breadboard


## Wiring ##

| Component       | Arduino Pin     |
| --------------- | --------------- |
| Ultrasonic VCC  |     5V          |
| Ultrasonic  GND |     GND         |
| Ultrasonic Trig |     Pin 10      |
| Ultrasonic Echo |     Pin 13      |
| Buzzer (+)      |     Pin 9       | 
| LED Pin (+)     |     Pin 11      |        



## Circuit Diagram ##

<img width="312" height="296" alt="image" src="https://github.com/user-attachments/assets/7b272dfe-77ff-43ae-beda-95ac75929cf6" />

https://github.com/user-attachments/assets/872674b5-2b30-4e2d-863a-c80c29c2fb4a


## How It Works ##

- Wire the circuit exactly as shown in the diagram .

- Upload the Arduino programming code via the Arduino IDE environment .

- Open the Serial Monitor to observe the real-time distance measurements .

- Test the system by placing your hand or an object in front of the Ultrasonic Sensor . if the object is within the threshold range,
     the LED should light up and the Buzzer should sound.
  

## Code ##

```cpp
const int trigPin = 10; //green
const int echoPin = 13; // orange
const int ledpin = 11;// led
const int buzzerPin = 9;

long duration;
float distance;

void setup()
{
    pinMode(buzzerPin, OUTPUT);
    pinMode(ledpin, OUTPUT);
    pinMode(trigPin, OUTPUT);
    pinMode(echoPin, INPUT);
    Serial.begin(9600);
}

void loop()
{
    measureAndControl();
    delay(100);
}

void measureAndControl()
{
    // Send trigger
    digitalWrite(trigPin, LOW);
    delayMicroseconds(2);
    digitalWrite(trigPin, HIGH);
    delayMicroseconds(10);
    digitalWrite(trigPin, LOW);

    // Read echo
    duration = pulseIn(echoPin, HIGH);

    // Convert to cm
    distance = duration * 0.0343 / 2;

    // Control logic
    if (distance > 0 && distance <= 200)
    {
        tone(buzzerPin, 1000);   // تشغيل الصوت
        digitalWrite(ledpin, HIGH);
    }
    else
    {
        noTone(buzzerPin);       // إيقاف الصوت
        digitalWrite(ledpin, LOW);
    }

    Serial.print("Distance: ");
    Serial.print(distance);
    Serial.println(" cm");
}
   
   

```


