(30 Min v-Session or a complete Workshop)

Prepare the **CELL-SCAN-Data** for some Numerical Model-Tests

1.	Import RAW-CELL Data into MS SQL ( e.g..)
2.	Extract “virtual-Device-Trails” recursively out of an source/Dest-File and show them in QGIS
        (..convert ODM.csv to JSON in VB.net (getTrailFromODM_V3) / write this as TRAIL into DB 
3.	Use this TrailData ( extract as CSV ) to visualize those Trails in QGIS


![datapreparation_1](https://user-images.githubusercontent.com/37293282/54862853-01cdfa80-4d41-11e9-968b-c30bac9611ba.jpg)

Comment:

I preferred MS SQL that time
…Some of the colleagues preferred  Panda or R…If there is deeper interest let us know…we ask them for a presentation!

As we have Week-Clusters :"MON” ;'TUE-THU'; 'FRI'; 'SAT';"SUN"
The Recursive loop in same time store the result for later analysis in the DB!

We use GQIS in this part of the Analysis to visualize the Trails.

QGIS provides very powerful features (Addons, Plugins ,..) to "Merge" and to correlate our data


As this all is “PATH...” we will also get in touch with the “Beauty of Data”…lets Inject the QGIS2ThreeJS with some ExtraCode to Produce this nice “thing”:  

.. the cellDataScans in 3 D:

![cellScandata_ThreeJS_1](https://user-images.githubusercontent.com/37293282/54862892-87ea4100-4d41-11e9-8bfa-6a2dc776567f.jpg)