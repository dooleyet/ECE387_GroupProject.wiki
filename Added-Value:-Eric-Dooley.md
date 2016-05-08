###Eric Dooley 
######My responsibilities for our project include the following
***
* **Drafted the initial proposal for our project**    
     After brainstorming with my team, we decided to use our knowledge from our midterm project to create a smart alarm clock system. This system would be intended to help our end users start their day. I drafted the initial proposal which included why we thought our product would be useful and our competitive advantage in the current market. Initial specs were also included in the proposal. After I completed the draft I sent it off the the rest of the team to make further edits before we sent off our final copy
* **Work collectively with Sanjay and Drew to develop code for the alarm clock part of our project**    
     This was the first part of our system which we designed. We decided to build our project in two different modules before we synced them together to create our final project. Drew Sanjay and I started building this module first. Our first step was to take apart our alarm clock and see what type of electrical circuitry we would be dealing with. We found that the alarm clock was powered by two AAA batteries and the way to turn off the sounding alarm is by moving a switch across a PCB board. When the switch was moved, the PCB would make a different connection in the circuit and shut off the alarm. Drew soldered up two wires to the alarm's PCB board and we then started to make our alarm clock circuit. After the wire connections were made, Drew and I wrote some test code to see if we could get a good reading from the pressure sensor to turn the alarm on and off. Sanjay and I worked on the second phase of development when we tried to set a time that one had to be standing on the pressure sensor in order to turn off. This functionality needed to be put into place in order to ensure that our end user would be completely awake and not just use the pressure sensor as a snooze button. Sanjay and I wrote the code so that in order for the alarm to shut off, one would have to be standing on the pressure sensor for a full 5 seconds. This was accomplished by initializing a count and controlling it through an if statement. The if statement would be true only if the analog signal from the pressure sensor was above a certain threshold. This concluded the development for the alarm clock. 
* **Wrote up the Welcome section of our Wiki home page**    
     This welcome section of our home page was written to help everyone easily navigate our github page.
* **Make the circuit diagram for the alarm clock**    
     After developing the alarm clock, I used the application Fritzing to design a circuit diagram and put it into the "Schematic" page of our wiki. 
* **Describe the alarm clock picture located in the Schematic page**    
     I also decided to add in a picture of the alarm clock to give our users an additional image to reference. 
* **Make the floor mat and attach the pressure sensor to it**    
     The floor mat is used to act as a surface that our users have to step on (thus activating the pressure sensor) in order to shut off the alarm system. The mat is constructed of soft felt bought from Walmart and a cardboard square cut out which the pressure sensor is tapped to. I decided to make the mat just big enough in order to cut down on the space a user can stand. The pressure was attached to where a user would put his or her left heel. This location was determined because the heel provides a flat wide surface where pressure would be applied to the sensor. 
* **Design the bill of materials page for our Wiki**    
     I also wrote up the bill of materials page with related costs for each part of our project. Also listed in the bottom of the page, I have attached links to the exact supplies which can be bought online. This page should be used to generate an idea of what types of supplies are included in our project as well as the relative cost one should expect for each part. 

###Sanjay Nevrekar

###Drew Lubawy

###Allan Irizary
######My responsibilities for our project include the following
***

* **Created a backup system in case errors occurred with initial design**    
     While creating the system, we had to decide on the method of transmitting a signal between the coffee machine and the alarm clock. Both Drew Lubway and I had experience in radio transmission, but through two alternative methods. My method involved using 2 transceivers (Nrf24L01), and would involve altering with the coffe machine's power chord. Drew's method involved using a transceiver (RFM22b) as well. Although my transceivers have a higher frequency(2.5GHz), Drew's transceiver can adjust it's frequency (240 to 930 MHz). After finding the EtekCity remote control power switch runs with a 433.92 MHz frequency, we agreed that Drew's method would be easier to use for this project. However, if we could not get the power switch to work, we would use my method. Therefore, I was asked to update my old project to be able to operate the coffee machine.  
* **Created the logo for Sunset Coffee**    
     Using Microsoft Paint, I created the logo for Sunset Coffee. It can be found on the home page of this Wiki.
* **Updated the Sources Page**    
     After discussing with the group, I found the product descriptions and specifications of each product item we used for the system and linked them in our "Sources Page". 
