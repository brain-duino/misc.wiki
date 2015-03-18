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
http://dirtypcbs.com/view.php?share=633

**29.12.2014**
visit to CCC

![setup](https://lh4.googleusercontent.com/-k0vfGkiqAjc/VKWJrgaRoEI/AAAAAAAAKSk/ViymrOsF8sg/w1222-h917-no/IMG_20141228_000951.jpg)

**18.03.2015**
updated v0.2

![board](https://lh6.googleusercontent.com/-ZIYb7NTPz_0/VQkq6hC0mrI/AAAAAAAAPSw/WUIpmXTQEbY/w639-h917-no/adc_breakout.png)
![schematics](https://lh4.googleusercontent.com/-fCUl5uyKuLc/VQkq6jicoyI/AAAAAAAAPSo/R2ev7zNsmCI/w1518-h710-no/schematics.png)

amp breakout

![amp](https://lh5.googleusercontent.com/-S-Qgq0WSpdk/VQkq6rTqX8I/AAAAAAAAPSs/qiEE2JgGN2Q/w857-h847-no/soic%2Bmsop_breakout_board.png)

soldering AD7173

![soldering](https://lh3.googleusercontent.com/-9pVieKFF4MU/VQku56QKeMI/AAAAAAAAPUw/36IzN3rUpRo/w688-h917-no/IMG_20150317_022707.jpg)

soldered

![soldered](https://lh3.googleusercontent.com/-wyl919qfjBU/VQku5xL6SJI/AAAAAAAAPUw/IFFCVsEsdT0/w688-h917-no/IMG_20150317_031345.jpg)

testing with Arduino

![testing](https://lh5.googleusercontent.com/-TW0gJJtYjcw/VQku54wtQPI/AAAAAAAAPUw/ytW0S4PDd1E/w1222-h917-no/IMG_20150317_042107.jpg)