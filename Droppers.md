# Droppers

## Initial Idea
With the two motors that were purchased by Connor and Sam, they can be used to automatically drop pH up and pH down into the system when the pH level is not at the ideal level for the plants. 

<img src="https://user-images.githubusercontent.com/70721251/218333395-b198b674-d09d-4b7d-b889-91c4e6ae2566.png"  width="300" height="300">

## What are peristaltic pumps?
Peristaltic pumps are pumps that can run on a continuous basic or used for precise applications. Often used in the medical field for precise dosage of medications, this type of pump can move fluids that are sterile or contain aggressive chemicals. 

These pumps can be easily cleaned and maintained as the fluid only comes in contact with the hose portion of the pump, rather than the motor that helps push the liquid through the hose. 

## Can this be connected to a pi?
In short, yes! Further research needs to be done to see what voltage the motor needs to run properly, and what pins on the pi are needed. In addition to this, I might need to connect a resistor to the circuit. This can all be tested through a breadboard first, but the proper voltage needs to be figured out so the motor isn't burnt out. 

## Thoughts
I'm thinking if I can connect this to the same pi that the atlas sensors are set up on, I can also go and make a script to get the data from the sensors to see if the ph level is high or low. Based on that, I can use one of the motors to drop liquid into the system to bring the ph to a better level. 

## Resources
1. https://forum.arduino.cc/t/automated-fluid-dropper/21190/5
1. https://forum.arduino.cc/t/dispensing-liquids/12145/6
1. https://forum.arduino.cc/t/how-can-i-use-a-water-level-sensor-to-turn-on-and-off-a-dc-motor/934203/7
1. https://www.medicaldesignbriefs.com/component/content/article/mdb/tech-briefs/21309
1. https://www.instructables.com/Control-peristaltic-pump-with-TA7291P-and-an-Ardui/
1. https://www.adafruit.com/product/1150
1. https://www.youtube.com/watch?v=LUbhPKBL_IU
