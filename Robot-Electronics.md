# Electronics

## How the DC Motors work with the Motor Driver (L2...N) and the MCU
TODO Francisca



## How the Ultrasonic Sensor HC-SR04 works

Ultrasonic Sensor HC-SR04 is a sensor that can measure distance. It emits an ultrasound at 40 000 Hz (40kHz) which travels through the air and if there is an object or obstacle on its path It will bounce back to the module. Considering the travel time and the speed of the sound you can calculate the distance.

The configuration pin of HC-SR04 is VCC (1), TRIG (2), ECHO (3), and GND (4). The supply voltage of VCC is +5V and you can attach TRIG and ECHO pin to any Digital I/O in your Arduino Board.

![image](https://user-images.githubusercontent.com/67638640/204840714-3456e1be-2a65-4010-8ba7-4ccb010eec7e.png)
![image](https://user-images.githubusercontent.com/67638640/204841052-1001b30b-4a0c-4dfc-8c66-60da36c59d21.png)
![image](https://user-images.githubusercontent.com/67638640/204841198-5ced7e75-5960-4a34-bec0-60917e3cc971.png)

In order to generate the ultrasound we need to set the Trigger Pin on a High State for 10 µs. That will send out an 8 cycle sonic burst which will travel at the speed sound and it will be received in the Echo Pin. The Echo Pin will output the time in microseconds the sound wave traveled.

![image](https://user-images.githubusercontent.com/67638640/204841433-41b6d29c-c5fb-4cac-9cc5-5b19bf377523.png)

For example, if the object is 20 cm away from the sensor, and the speed of the sound is 340 m/s or 0.034 cm/µs the sound wave will need to travel about 588 microseconds. But what you will get from the Echo pin will be double that number because the sound wave needs to travel forward and bounce backward. So in order to get the distance in cm we need to multiply the received travel time value from the echo pin by 0.034 and divide it by 2.

![image](https://user-images.githubusercontent.com/67638640/204841968-2487a943-14bf-4860-89a3-7a9b28e956a5.png)
