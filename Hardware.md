**05.05.2014**
The AD7173 needs a similar small breakoutboard:
![smallbreakoutboard](https://lh3.googleusercontent.com/-OxBaq5qtVwo/U2uqFnokCuI/AAAAAAAAHQI/dGNw9BaHRio/w980-h735-no/IMG_20140507_232431.jpg)

**10.05.2014**
breakoutboard design with 24 pins
* 1 pin -> GPIO
* 4 pins -> SPI
* 3 pins -> power pin
* 16 pins -> ADC channels

***

* pin 20 <--> 3.3V <--> 0.1uF <--> GND
* pin 40 <--> 6 <--> 0.1uF
* pin 8 & 39 & 41 <--> GND
* pin 9 & 10 <--> 5V <--> 0.1uF
* pin 7 & 22 <--> 0.1uF x 2 <--> GND
* pin 23 <--> pull down to GND with 10k
* pin 11 <--> POWER LED <--> 10k <--> 5V
* pin 17 & 19 <--> pull up to 3.3V with 10k

***

![breakout](https://lh5.googleusercontent.com/-2g9lA3yE-po/U3bTLa1K0UI/AAAAAAAAHbM/MjgDLxOzK34/w606-h884-no/breakout.png)