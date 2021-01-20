# Jetson-Inference Custom Training

## Object Detection
### Data Format: 
    1) PASCAL VOC

    2) Open Images

```
‣ test/
	• image01.jpg
	• image02.jpg
	• image03.jpg
‣ train/
	• image04.jpg
	• image05.jpg
	• image06.jpg
‣ validation/
	• image07.jpg
	• image08.jpg
	• image09.jpg

‣ class-descriptions-boxable.csv
‣ sub-test-annotations-bbox.csv
‣ sub-train-annotations-bbox.csv
‣ sub-validation-annotations-bbox.csv
‣ test-annotations-bbox.csv
‣ train-annotations-bbox.csv
‣ validation-annotations-bbox.csv
```

- `class-descriptions-boxable.csv`:
```
/m/011k07,Tortoise
/m/011q46kg,Container
/m/012074,Magpie
/m/0120dh,Sea turtle
/m/01226z,Football
/m/012n7d,Ambulance
/m/012w5l,Ladder
/m/012xff,Toothbrush
/m/012ysf,Syringe
/m/0130jx,Sink
```

- `sub-test-annotations-bbox.csv`:
```
ImageID,Source,LabelName,Confidence,XMin,XMax,YMin,YMax,IsOccluded,IsTruncated,IsGroupOf,IsDepiction,IsInside,id,ClassName
000e4e7ed48c932d,freeform,/m/0cyhj_,1,0.324938,0.614965,0.527702,0.969808,0,0,0,0,0,/m/0cyhj_,Orange
0079ae4be5f70d5b,freeform,/m/0cyhj_,1,0.0,0.999624,0.0,1.0,0,0,0,0,0,/m/0cyhj_,Orange
087ede7d6249ed0a,freeform,/m/0cyhj_,1,0.102235,0.276411,0.024026,0.214786,0,0,0,0,0,/m/0cyhj_,Orange
087ede7d6249ed0a,freeform,/m/0cyhj_,1,0.36204200000000003,0.5653630000000001,0.16134500000000002,0.324525,0,0,0,0,0,/m/0cyhj_,Orange
087ede7d6249ed0a,freeform,/m/0cyhj_,1,0.576044,0.832003,0.29904400000000003,0.413286,0,1,0,0,0,/m/0cyhj_,Orange
109db2b76aa768ba,freeform,/m/0cyhj_,1,0.413468,0.932659,0.22964,0.8799170000000001,1,0,0,0,0,/m/0cyhj_,Orange
14aac18fd7edf637,freeform,/m/0cyhj_,1,0.0008789999999999999,1.0,0.00023999999999999998,1.0,0,0,1,0,0,/m/0cyhj_,Orange
1546707ca6fb4ad4,freeform,/m/0cyhj_,1,0.000102,0.999977,7.000000000000001e-06,1.0,0,0,1,0,0,/m/0cyhj_,Orange
174367013a084a46,freeform,/m/0cyhj_,1,0.5203979999999999,0.849578,0.230841,0.753215,0,0,0,0,1,/m/0cyhj_,Orange
```


- `test-annotations-bbox.csv`:
```
ImageID,Source,LabelName,Confidence,XMin,XMax,YMin,YMax,IsOccluded,IsTruncated,IsGroupOf,IsDepiction,IsInside
000026e7ee790996,freeform,/m/07j7r,1,0.071905,0.145346,0.206591,0.391306,0,1,1,0,0
000026e7ee790996,freeform,/m/07j7r,1,0.439756,0.572466,0.264153,0.435122,0,1,1,0,0
000026e7ee790996,freeform,/m/07j7r,1,0.668455,1.000000,0.000000,0.552825,0,1,1,0,0
000062a39995e348,freeform,/m/015p6,1,0.205719,0.849912,0.154144,1.000000,0,0,0,0,0
000062a39995e348,freeform,/m/05s2s,1,0.137133,0.377634,0.000000,0.884185,1,1,0,0,0
0000c64e1253d68f,freeform,/m/07yv9,1,0.000000,0.973850,0.000000,0.043342,0,1,1,0,0
0000c64e1253d68f,freeform,/m/0k4j,1,0.000000,0.513534,0.321356,0.689661,0,1,0,0,0
0000c64e1253d68f,freeform,/m/0k4j,1,0.016515,0.268228,0.299368,0.462906,1,0,0,0,0
0000c64e1253d68f,freeform,/m/0k4j,1,0.481498,0.904376,0.232029,0.489017,1,0,0,0,0
```

### Train
- Train with data format VOC `python3 train_ssd.py --dataset-type=voc --data=data/datadir --model-dir=models/datadir --batches=4 --epochs=30`