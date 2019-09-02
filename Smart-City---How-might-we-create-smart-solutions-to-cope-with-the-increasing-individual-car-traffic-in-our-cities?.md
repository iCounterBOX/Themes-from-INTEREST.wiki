Magenta Shift - How might we create smart solutions to cope with the increasing individual car traffic in our cities?”

Some of the most urgent themes and topics in our huge City´s is TRAFFIC! Too many traffic and all the negative Side-Effects like Bad Air, fine-dust (Feinstaub), Accidents, Climate, Stress...etc.
There are lots of different Ideas currently going around on how to solve this issue. In our Shift Hackathon we put ONE possible "Solution" on the table for a deeper view and analysis.

**TAXI & BUS-Line for Carpool-Drivers ( Fahrgemeinschaften )**

Cars occupied with more than 1 Person ( optimum 4 ) should get allowed to use prioritized Road-Lines like ( Taxi - or Bus-line ). There is currently lots of political discussion on this topic ( https://www.stuttgarter-nachrichten.de/inhalt.e-scooter-und-fahrgemeinschaften-scheuers-busspur-plaene-ernten-kritik.d9171295-3cfc-40e3-995a-78169776964a.html ).

Either way - "things" like that will come and from a developers perspective we face fascinating technical challenges!

**# VEHICLE OCCUPANCY DETECTION (VOD)**

In THIS experiment here we will use a Camera to detect if there is only 1 Person ( the Driver ) sitting in a car - or many.
we will need_
* Camera - or Video-Source-Material with CAR-Trafic where we have "view" on people "sitting in the car"

![image](https://user-images.githubusercontent.com/37293282/63667299-87177880-c7d3-11e9-8140-bf0197eff78a.png)

* A PRE-SELECTOR-MODEL-GENERATOR (Helper-Tool) ...using TensorFlow and Python to detect CAR´s in a video-stream. Once an object is detected as a CAR it is extracted and stored as a single image - This step will produce the Training-Material for the convolutional-Model in the next Step.



![image](https://user-images.githubusercontent.com/37293282/63668650-f7c09400-c7d7-11e9-9b4c-025cef41a8fb.png)


**Pro: The PRE-SELECTOR is working perfectly.**.is detecting CARS and is creating single images.

**Con:** The mp4-Video (from youtube)  is not optimal! The Cam-angel is not good..we need a perspective like "Car-Speed-Distance-Cam" - in  a next step we will try with Action-Cam to produce better Training-Material.

# First Classifier (CNN - convolutional neural network):

In the process described above we basically created the Training-Material  ( ONE / TWO ).
Pictures with one Person in a car:

![image](https://user-images.githubusercontent.com/37293282/64100899-e691fd00-cd6c-11e9-9fea-a1e0e06dae69.png)

Pictures with 2 Persons in a car:

![image](https://user-images.githubusercontent.com/37293282/64100995-1a6d2280-cd6d-11e9-8ee0-b38eb412c8ee.png)

First prediction...based on the model:

![image](https://user-images.githubusercontent.com/37293282/64109291-6aed7b80-cd7f-11e9-94d5-8625c0e0be71.png)




**ISSUE: **
It is quite obvious that this is NOT a good "Material" for our goal (occupancy in car). Bad angle, too many car!, not specified to the windChield, etc - BUT just to check the basic functionality of the mechanics concerning, training, modeling etc is was better than nothing.



**Remark:**
VOD is under heavy development - so nothing is fix or final...time by time i will document here the progress, findings, deadEnds, issues,.. I am newbie in MachineLearning ( ML ) - appreciate any kind of technical contact or discussion on this.. 


**CODE-Sources:**

Base for the PRE-Selector is google TensorFlow (PY):  
https://tensorflow-object-detection-api-tutorial.readthedocs.io/en/latest/camera.html
openCV-FineTuning and Experiment:
https://github.com/iCounterBOX/Themes-from-INTEREST/wiki/openCV.js-SandBox-Filter-GUI

**THIS** - current version of PRE-SELECTOR: 
https://github.com/iCounterBOX/Themes-from-INTEREST/tree/master/EXAMPLES/carOccupancyDetection

**Smart-City / Brainstorming / Links:**

https://www.etventure.de/blog/smart-city-blues-5-gruende-warum-viele-staedte-noch-nicht-schlau-sind/


