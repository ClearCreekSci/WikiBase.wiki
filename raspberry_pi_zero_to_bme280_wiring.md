<-- [Back to weather logger project home](https://github.com/ClearCreekSci/WikiBase/wiki/wiki-weatherlogger-project-home)

## Wiring Diagram

The two diagrams below indicate how the pins on the Raspberry Pi Zero should be connected to the pins on the Adafruit BME280. The first diagram shows how to connect the two boards using the Adafruit STEMMA QT/Qwiic cables. The second diagram shows how to connect the two boards using 4 female-to-female jumper wires.

### With Adafruit STEMMA QT/Qwiic Cable
```

                 +---------------------------------------+
                 |               BME280                  |
                 +-----+                           +-----+ 
  |--------------+ GND | black              yellow | SCK +
  |          +---+ VIN | red                  blue | SDI +
  |       +--|---+ SDI | blue                  red | VIN +
  |    +--|--|---+ SCK | yellow              black | GND +
  |    |  |  |   +-----+                           +-----+
  |    |  |  |   |                                       |
  |    |  |  |   |                                       |
  |    |  |  |   |       V   3   G   S   S   S           |
  |    |  |  |   |       I   V   N   C   D   D   C       |
  |    |  |  |   |       N   O   D   K   O   I   S       |
  |    |  |  |   |       o   o   o   o   o   o   o       |
  |    |  |  |   +---------------------------------------+
  |    |  |  |
  |    |  |  |
  |    |  |  |                           
  |    |  |  |                          
  |    |  |  |                            
  +----|--|--|----------------------------+
       |  |  |                            |
       |  |  |                            |
       |  |  |      +----------------+    |
       |  |  +------|o 1 3.3v  5v 2 o|    |
       |  +---------|o 3 SDA   5v 4 o|    |
       +------------|o 5 SCL  GND 6 o|----+
                    |o 7          8 o|
                    |o 9         10 o|
                    |o 11        12 o|
                    |o 13        14 o|
                    |o 15        16 o|
                    |o 17        18 o|
                    |o 19        20 o|
                    |o 21        22 o|
                    |o 23        24 o|
                    |o 25        26 o|
                    |o 27        28 o|
                    |o 29        30 o|
                    |o 31        32 o|
                    |o 33        34 o|
                    |o 35        36 o|
                    |o 37        38 o|
                    |o 39        40 o|
                    +----------------+
```


### With female-to-female jumper wires
```
         +---------------------------------------+
         |               BME280                  |
         +-----+                           +-----+ 
         + GND | black              yellow | SCK +
         + VIN | red                  blue | SDI +
         + SDI | blue                  red | VIN +
         + SCK | yellow              black | GND +
         +-----+                           +-----+
         |                                       |
         |                                       |
         |       V   3   G   S   S   S           |
         |       I   V   N   C   D   D   C       |
         |       N   O   D   K   O   I   S       |
         |       o   o   o   o   o   o   o       |
         +-------+-------+---+-------+-----------+
                 |       |   |       |
                 |       |   |       |
                 |       |   |       |
                 |       |   |       |
       +---------+       |   |       |
       |                 |   |       |
       |  +--------------|---|-------+
       |  |              |   |
       |  |  +-----------|---+
       |  |  |           |
       |  |  |           +----------------+
       |  |  |                            |
       |  |  |      +----------------+    |
       +--|--|------|o 1 3.3v  5v 2 o|    |
          +--|------|o 3 SDA   5v 4 o|    |
             +------|o 5 SCL  GND 6 o|----+
                    |o 7          8 o|
                    |o 9         10 o|
                    |o 11        12 o|
                    |o 13        14 o|
                    |o 15        16 o|
                    |o 17        18 o|
                    |o 19        20 o|
                    |o 21        22 o|
                    |o 23        24 o|
                    |o 25        26 o|
                    |o 27        28 o|
                    |o 29        30 o|
                    |o 31        32 o|
                    |o 33        34 o|
                    |o 35        36 o|
                    |o 37        38 o|
                    |o 39        40 o|
                    +----------------+
                   Raspberry Pi Zero W or 
                    Raspberry Pi zero2 W
```

<-- [Back to weather logger project home](https://github.com/ClearCreekSci/WikiBase/wiki/wiki-weatherlogger-project-home)