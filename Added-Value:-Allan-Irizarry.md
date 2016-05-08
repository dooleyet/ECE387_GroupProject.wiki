###Allan Irizary
######My responsibilities for our project include the following
***

* **Created a backup system in case errors occurred with initial design**    
   While creating the system, we had to decide on the method of transmitting a signal between the coffee machine and the alarm clock. Both Drew Lubway and I had experience in radio transmission, but through two alternative methods. My method involved using 2 transceivers (Nrf24L01), and would involve altering with the coffe machine's power chord. Drew's method involved using a transceiver (RFM22b) as well. Although my transceivers have a higher frequency(2.5GHz), Drew's transceiver can adjust it's frequency (240 to 930 MHz). After finding the EtekCity remote control power switch runs with a 433.92 MHz frequency, we agreed that Drew's method would be easier to use for this project. However, if we could not get the power switch to work, we would use my method. Therefore, I was asked to update my old project to be able to operate the coffee machine.

    The way this backup system worked would be similar to the design used. However, instead of the Etekcity outlet switch, my system used a IRF520NPbF MOSFET Transistor, implemented into the power line of the coffee machine. When the signal is recieved by the receiving transceiver, the arduino would then activate the transistor, turning on the coffee machine. As stated before, because my system involved actually cutting into the power chord of the coffee machine, while Drew's system was more simple, the group agreed to use Drew's system.
* **Created the logo for Sunset Coffee**    
   Using Microsoft Paint, I created the logo for Sunset Coffee. It can be found on the home page of this Wiki.
* **Updated the Home Page**    
   On the Home page, I added the descriptions of what Sunset Coffee is, and the reasoning behind creating it.
* **Updated the Sources Page**    
   After discussing with the group, I found the product descriptions and specifications of each product item we used for the system and linked them in our "Sources Page". 
* **Updated the Final Report**    
   I updated the "How to operate" section of the Final Report.
