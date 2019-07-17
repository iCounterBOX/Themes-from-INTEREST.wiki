# opencv_WebcamGUI ( still in Development )

https://github.com/iCounterBOX/Themes-from-INTEREST/blob/master/EXAMPLES/opencv_WebcamGUI_V4.html


this app helps to understand the different openCV-Filters and how to combine them.
All credits to this guy ( i found this codePen ): https://codepen.io/anon/pen/vwRQEQ

![grafik](https://user-images.githubusercontent.com/37293282/59172932-e3f78100-8b4a-11e9-8f27-354afb0f6628.png)

I modified the original (codePen) in a way that we can "play" with different open-CV-filters..The original version modified the webcam-signal with only the selected filter from the menu ( e.g BLUR ) - this is very good just to run a specific filter on the cam-stream.

What i need is some openCV filter combination - e.g. for some Motion-Detection. As a newbie in ML, openCV etc it is hard to combine the different filters and options what opencv.js is offering.
Now i can run the cam with a specific filter combination and can change in realTime the Filter-Settings.

This all is R&D and in devel-State...so in case of further adapting ... debugger is our best friend! 
How to adapt ..or modify:

begin section i modified..the menu only is able to set and change the filter-Parameters ( not calling individual filter any-more!!)
![grafik](https://user-images.githubusercontent.com/37293282/59173105-992a3900-8b4b-11e9-9bcd-6bda8ec6aeb2.png)

currently (yesterday) i have this motion-detector.test-method as a function.
![grafik](https://user-images.githubusercontent.com/37293282/59173246-4ef58780-8b4c-11e9-81c4-3876c8d7c747.png)

the "individual filter-routine" itself just place in the code:

![grafik](https://user-images.githubusercontent.com/37293282/59173325-b3184b80-8b4c-11e9-9468-7e39d793dced.png)
  
Example / Bullet-Target Detection:

I took this example here and build from this the Method: BulletsInTarget();

![grafik](https://user-images.githubusercontent.com/37293282/59366825-37c8bc80-8d3b-11e9-96a5-9d130ba833af.png)

![grafik](https://user-images.githubusercontent.com/37293282/59366940-6a72b500-8d3b-11e9-9087-84b85b295ed7.png)

![grafik](https://user-images.githubusercontent.com/37293282/59367088-b887b880-8d3b-11e9-9456-06b34d55844c.png)

**Install/Setup**

..just download opencv_WebcamGUI_Vx.html
in the same folder copy the jslib folder
can be started directly in a browser: e.g.::
file:///D:/ALL_DEVEL/ALL_ThreeJS_OpenCV/openCV_VideoProcessing_GUI_CodePen/opencv_WebcamGUI_V4.html


_comments with_   // CK   ... point to parts in the code where i made my adaptions




 