We have chose to separate digital and analog sensors. Digital sensors can are directly connected on the microcontroller, or with few components. For analog, we need an interface to convert analog to digital.

## Digital sensors

### Wind Speed
We can use anemometers using ILS captors, it work like a simple switch and need just a pull-up resistor to connect it to the &micro;c.

### RPM



## Analog sensors

### Wind Speed
Others anemometer like NRG #40 work like a generator. It's a sinusoidal signal. Voltage and frequency change with the wind. Need to convert in a TTL signal. 

### Wind Direction
Lots of windvane are just a potentiometer. Need to connect on a AD converter.

### Voltage

### AC Voltage
We chose to use a simple transformer to have a image of the grid voltage. 

### DC Voltage
We chose to use a simple potential divider.

### Current

### AC Current
To measure the AC current we chose to use a current transformer.

### DC Current
To measure the DC current we have to way : shunt or hall effect.

### Temperature
For the moment, it's not a priority but we talk about battery temp, anemometer frozen?, air temperature - air density...

### Time/date
The more heavy is to use a real time clock and read this information when we want save save the data.