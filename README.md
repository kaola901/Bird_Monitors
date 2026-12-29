# Bird_Monitors

Bird_Monitors is an on-site seven-class bird detection dataset collected from fixed river and lake monitoring cameras. Targets are often small and appear against water, shore and vegetation. Images are 2560×1440 or 1920×1080.

The released split is site-day: images from the same site on the same day stay in only one of train, val or test. Site names are not retained on the images. The site-name overlay is covered; other camera OSD such as timestamps may remain. Use the latest release.

## Classes

| ID | Name |
|----|------|
| 0 | egret |
| 1 | coot |
| 2 | spot_billed_duck |
| 3 | magpie |
| 4 | oriental_turtle_dove |
| 5 | spotted_dove |
| 6 | black_crowned_night_heron |

## Splits

| Split | Images | Boxes |
|-------|--------|-------|
| Train | 2152 | 3038 |
| Val | 270 | 498 |
| Test | 280 | 481 |
| Total | 2702 | 4017 |

| Class | Train | Val | Test | Total |
|-------|------:|----:|-----:|------:|
| egret | 1305 | 361 | 95 | 1761 |
| coot | 436 | 26 | 199 | 661 |
| spot_billed_duck | 257 | 9 | 35 | 301 |
| magpie | 475 | 28 | 29 | 532 |
| oriental_turtle_dove | 138 | 59 | 80 | 277 |
| spotted_dove | 373 | 10 | 37 | 420 |
| black_crowned_night_heron | 54 | 5 | 6 | 65 |

## Directory layout

```text
Bird_Monitors/
  data.yaml
  classes.txt
  images/train
  images/val
  images/test
  labels/train
  labels/val
  labels/test
```

Each label file is a YOLO txt file with the same stem as the corresponding image. Each line is:

```text
class_id x_center y_center width height
```

All coordinates are normalised to `[0, 1]`.

`classes.txt` lists the class names in ID order.

## data.yaml

```yaml
path: .
train: images/train
val: images/val
test: images/test
nc: 7
names:
  0: egret
  1: coot
  2: spot_billed_duck
  3: magpie
  4: oriental_turtle_dove
  5: spotted_dove
  6: black_crowned_night_heron
```

## Download

Download `Bird_Monitors.zip` from the latest release:

https://github.com/kaola901/Bird_Monitors/releases/latest
