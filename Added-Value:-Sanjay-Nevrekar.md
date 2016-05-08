###Sanjay Nevrekar
######My responsibilities for our project include the following
***

* **Building the alarm clock module with Eric and Drew**  
After we separated our project into two separate modules--one that used input from the pressure sensor to turn off the alarm clock and one that received a signal from the alarm clock module to start the coffee machine--Eric, Drew, and I began working on building the circuit and code necessary to take data from the pressure sensor and use it to turn off the alarm clock after the desired amount of time. The objective was to have the pressure sensor detect whether or not someone was standing on it and then turn the alarm off after five seconds of standing.     
First, we took apart the alarm clock to investigate its circuitry and discover how we could turn the alarm on or off without affecting the basic functions of the clock. A slide switch turned the alarm function on and off. In the "on" position, two metal leads were connected to complete a circuit. In the "off" position, the circuit was broken. We devised our own switch that we could control using a MOSFET.    
As shown in the diagram on our Schematic page, the base of the MOSFET is connected to digital output pin 3 on the Arduino. This pin is initialized to HIGH, such that five volts flows through the transistor and powers the alarm function of the clock. Writing this pin LOW breaks that connection and turns off the alarm. After arriving at this solution, we proceeded to build the circuit shown on the Schematic page.    
Code was then needed to determine when to turn the alarm clock off. After testing the values that were fed into the Arduino for different levels of force applied to the pressure sensor, I developed an algorithm that incremented a counting variable for each loop that the pressure sensor supplied data over a certain threshold value, such that noise was filtered out but the sensor did not need to be pressed too hard. Once this count variable reached the equivalent of five seconds, pin 3 was set LOW and the alarm turned off.    

* **Drawing alarm clock schematic**  
After we got the circuit working, I used Fritzing to draw the schematic for the alarm clock module. Eric drew the circuit diagram.

* **Drawing coffee maker schematic and circuit diagram**  
Once the transceiver could successfully take a signal and turn on the coffee maker, I used Fritzing to draw the schematic and circuit diagram.

* **Contributing to the Final Report**    
I wrote the Issues and Limitations section and provided general edits for clarity.