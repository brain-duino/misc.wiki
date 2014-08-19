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

* pin 8 `&` 21 `&` 39 `&` 41 `<-->` GND
* pin 7 `&` 22 `<-->` 0.1uF `x 2` `<-->` GND
* pin 23 `<-->` 10k `<-->` GND `(pull down)`
* pin 20 `<-->` 3.3V `<-->` 0.1uF `<-->` GND
* pin 11 `<-->` LED `<-->` 10k `<-->` 5V `(POWER)`
* pin 17 `&` 19 `<-->` 10k `<-->` 3.3V `(pull up)`
* pin 9 `&` 10 `&` 40 `<-->` 5V `<-->` 0.1uF `<-->` GND

***

![breakout](https://lh4.googleusercontent.com/-NihPE8mjAio/U3rgbXWBJeI/AAAAAAAAHf0/U97GI2UXunw/w606-h884-no/breakout.png)

To order it from www.dirtypcbs.com
http://dirtypcbs.com/view.php?share=633&accesskey=be87454789cc77b6adc7a9df85ead0ff