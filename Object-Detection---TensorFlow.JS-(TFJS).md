This is my first try with Object Detection using TensorFlow.JS

I followed those links and tutorials  credits and thanks to those authors:..

https://github.com/tensorflow/tfjs-models/tree/master/coco-ssd
https://medium.com/@erdemisbilen/building-realtime-object-detection-webapp-with-tensorflow-js-and-angular-a4ff5062bdf1
Nice code..- bit i prefered the "classic" integration of JS-Libs and do not use React..but good hints:
https://codesandbox.io/s/z364noozrm
Helped a lot - I cloned this and adapted till my "variant" was working fine:
https://github.com/victordibia/handtrack.js

# Target and concept:

Target and reason to use the JavaScript version of TensorFlow - i need it compact..finally a capsulated "box" ..no dependency of being online while the application is running...
Plan is to combine this kind of DETECTION with my research on BEACON-Scans! ( see please my [TRILATERATION](https://github.com/iCounterBOX/Trilateration-with-NodeMCU-8266) repository )

this is finally everything what i need for the Object-Detection with JS:
  
  > <script src="jslib/tf.min.js"></script>
  > <script src="jslib/coco-ssd.js"></script>	
  
# Result:

![grafik](https://user-images.githubusercontent.com/37293282/55776256-6953ac00-5a9c-11e9-9847-4ed5f2481bda.png)

Code:
https://github.com/iCounterBOX/Themes-from-INTEREST/tree/master/EXAMPLES


# Conclusion:

During implementation i only faced some issues with canvas and on how to overlap them with the video...This part is not perfect currently. but is working...will be adapeted asap ( hopefully ).
Nevertheless its working great and for me as newbee in ML stuff a good starting point to digg deeper into neural NW etc..

