**Anonymized CELL Data**

In Jan. 2019 we joined the TmTm Hackathon in Bonn. Our challenge was to figure out new UseCases based on Anonymized CELL Data. 
Focus: Analysing the movement and traffic flows based on anonymized signaling data from the mobile network ( Mobile Devices ) ( Funkzellen-Daten ).

some examples:

**Arriving and Leaving per Cell** and over Time:

**Mode,Date,Cell,**04,05,06,07,08,09,10,11,12,13,14,15,16,17,18,19,20,21,22,23,00+1,01+1,02+1,03+1
arrivals,2018-03-10,4711,0,34,51,72,130.0,194,236,322,287,294,339,298,29,245,245,234,184,141,115,106,80,62,48,49
...
departures,2018-02-10,6,140,155,379,688,881,535,384,363,367,443,416,403,430,384,450,391,356,286,270,199,162,81,44,139

CELL as a polygone:

wkt_geom,id,Size,Count__Cell
"POLYGON ((11.5 48.16,11.57 48.16,11.57 48.16,11.5 48.16,11.57 48.16))",6,500,
"POLYGON ((11.57 48.16,11.58 48.16,11.58 48.16,11.57 48.1,11.5 48.16))",8,500,

Moves from Cell to Cell over Time ( TRAILS ):

source 	target 	 startTime 	arrivalTime 	when? 	count
8211 	15123 	        18 	        18 	MON 	13
8205 	12629 	        10 	        10 	MON 	16
82281 	8997 	        9 	        9 	Thu 	21

Activity and Hotspot checks:

CELL 	Time/Hr cluster count
102 	1 	MON 	4444
123 	2 	MON 	555
44 	3 	MON 	7777

Depending on contractual obligations data of higher granularity is possible! ( Gender, Age, Overnights etc ).


![QGIS_Trails](https://user-images.githubusercontent.com/37293282/54862550-02fd2880-4d3d-11e9-8a71-208da33125af.jpg)

Conclusion:

The Civil usage of this kind of data is absolutely ok and impact lots of chances and benefit for business, jobs, marketing and so on. The Data is highly anonymized and under extreme observation due to DSGVO. It is a perfect "Tool" for any planning in areas with huge amount of people...

BUT the Usage of this kind of Data by LAW enforcement ( our Government ) is CRITICAL. There is growing evidence that ( as so often ) the government is MISUSING this technology to control their citizens!
Funkzellen-Abfrage..https://www.youtube.com/watch?v=W1ZvaVjU22A

From my perspective this kind of technology need a wide and open Discussion. People need to KNOW the CHANCE and Benefits out of this  technology AND RISKS of misusage ( e.g how our Government is doing ! )

![BillBoardsl_Munich_Center_ZoomView](https://user-images.githubusercontent.com/37293282/54862620-b239ff80-4d3d-11e9-925e-0b748088c0e7.png)

