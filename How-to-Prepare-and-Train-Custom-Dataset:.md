# How to Prepare Custom Data Set:


1) Label with labelImg:
```
python3 labelImg.py
```

2) Copy label text and images into data/obj


3) Create split list from darknet folder
```
python3 createlist.py
```


4) Train network with
```
 ./darknet detector train data/obj.data cfg/yolov4-tiny-custom_tomato.cfg yolov4-tiny.conv.29 -map
```
