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

**a_carOccupancy_PreSelector_Cars_V2.py**

...using TensorFlow and Python to detect CAR´s in a video-stream. Once an object is detected as a CAR it is extracted and stored as a single image - This step will produce the Training-Material for the convolutional-Model in the next Step.

![image](https://user-images.githubusercontent.com/37293282/64146063-b9e8ee80-ce1b-11e9-885a-f3ef13b99533.png)


**b_carOccupancy_PreSelector_WindshieldFromCars_V1.py**

It is Extracting the windShiels from those (single)-CAR-Images. We can draw a rectangle on a (example) Car-Picture ( one from the extraction from step one ). This is then the region to crop our windshield.

![image](https://user-images.githubusercontent.com/37293282/64146784-88bded80-ce1e-11e9-99c8-17c74ad3a7f2.png)

(once we presse "q" the app run and crop those regions and store the winshield-Pics in a folder)

![image](https://user-images.githubusercontent.com/37293282/64146739-63c97a80-ce1e-11e9-9450-9126b2f12131.png)

Now we have 1500 single  pics:

![image](https://user-images.githubusercontent.com/37293282/64147150-b6effd00-ce1f-11e9-8e95-8f54a20e302a.png)
Unfortunately this Training material need now to get separated, splitted and stored in 2 Folders - ONE for ONE person in a car - other for TWO person in a car.

**c_carOccupancy_createCNNmodel_H5_V1.py**

Making the CNN - convolutional neural network ( H5 ). In the process described above we basically created the Training-Material  ( ONE / TWO ). Pictures with one Person in a car:

![image](https://user-images.githubusercontent.com/37293282/64100899-e691fd00-cd6c-11e9-9fea-a1e0e06dae69.png)

Pictures with 2 Persons in a car:

![image](https://user-images.githubusercontent.com/37293282/64100995-1a6d2280-cd6d-11e9-8ee0-b38eb412c8ee.png)

**d_carOccupancy_predictionTest_against_OurNewModel_V1.py**

![image](https://user-images.githubusercontent.com/37293282/64322615-34a03e00-cfc3-11e9-8dd3-a923780a54c4.png)


**Conclusion:**
Step a to d ( the py-apps ) provide us a very basic example on how to classify Images, create a Keras-CNN-Model and finally predict (e.g. Cars ) out from a video-stream what the system "Learned". For the moment and for my first learning fine!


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


