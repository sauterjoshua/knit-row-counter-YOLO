# knit-row-counter-YOLO

Hold your knitting up to the camera and let it count the rows for you.

**Status:** early development. Nothing is usable yet, see the [Roadmap](#roadmap).

## Overview

knit-row-counter-YOLO is a computer-vision tool for knitters. You hold your work in progress in front of a camera, and the program detects the individual stitches, counts how many rows you have already knitted and how many stitches each row has. It then checks this against a pattern file you provide (for example "Row 12: +2 stitches") and tells you when it is time to increase or decrease. No more counting rows in your head or with tally marks.

The first version targets **stockinette fabric in a single, uniform yarn**. Other stitch types come later.

## How it works

```
camera frame ──► YOLO stitch detector ──► stitch centers (x, y)
                                                │
                                                ▼
                                 cluster by y-position ──► rows
                                                │
                                                ▼
                         row count + stitches per row (width)
                                                │
                                                ▼
                     compare with pattern ──► "Row 12: increase 2 stitches"
```

1. **Detect:** a fine-tuned YOLO model (starting with YOLO11n) finds every stitch in the image.
2. **Group into rows:** the stitch centers are clustered by their vertical position. Each cluster is one row.
3. **Measure:** the number of clusters is the row count, the number of stitches in a cluster is the width of that row.
4. **Match the pattern:** the current row and width are compared with the pattern file, and the program shows the next increase or decrease.

## Features

Planned for the MVP:

- Stitch detection with a custom-trained YOLO model
- Automatic row counting by clustering stitch positions
- Stitch count (width) for every row
- Pattern files in YAML or JSON
- Increase/decrease hints based on the current row
- Warning when the detected width does not match what the pattern expects

### Pattern file (draft)

The format is not final yet. A first idea:

```yaml
name: Simple sleeve
cast_on: 40            # stitches in the first row
instructions:
  - row: 12
    change: +2         # increase 2 stitches
  - row: 24
    change: +2
  - row: 48
    change: -4         # decrease 4 stitches
```

## Tech stack

| Area | Tool |
| --- | --- |
| Language | Python 3.10+ |
| Stitch detection | [Ultralytics YOLO](https://github.com/ultralytics/ultralytics) (YOLO11n, fine-tuned) |
| Camera and images | OpenCV |
| Row clustering | NumPy / scikit-learn |
| Pattern files | PyYAML / JSON |
| Labeling | Roboflow or Label Studio |

### Dataset

- Own photos of stockinette fabric, single uniform yarn
- One class: `stitch`
- Target size: about 200 to 500 labeled images
- Exported in YOLO format

Datasets and trained weights are not committed to this repository (see [`.gitignore`](.gitignore)).

## Roadmap

- [ ] **1. Train YOLO on stitches:** collect and label the dataset, fine-tune YOLO11n
- [ ] **2. Count rows:** cluster stitch centers by y-position
- [ ] **3. Row width:** output the stitch count for every row
- [ ] **4. Pattern hints:** load a pattern file and show increase/decrease hints
- [ ] Live camera mode
- [ ] Better robustness against lighting, perspective and edges
- [ ] More stitch types (garter, ribbing, ...) and yarns

### Known challenges

- **Lighting:** shadows and glare change how stitches look.
- **Perspective:** tilted or curved fabric distorts the rows and makes y-clustering harder.
- **Edges and seams:** stitches at the selvedge or near seams are often only partly visible.

A fixed camera angle (for example a phone on a stand) helps a lot.

## Installation

_Placeholder, will be filled in once the first version runs._

```bash
git clone https://github.com/sauterjoshua/knit-row-counter-YOLO.git
cd knit-row-counter-YOLO
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt   # not available yet
```

## Usage

_Placeholder, commands and options may change._

```bash
# Train the stitch detector
yolo detect train data=data/stitches.yaml model=yolo11n.pt epochs=100 imgsz=640

# Count rows in a photo (planned)
python -m knit_yolo count path/to/photo.jpg --pattern patterns/sleeve.yaml

# Live camera mode (planned)
python -m knit_yolo live --pattern patterns/sleeve.yaml
```

## License

This project is licensed under the [GNU Affero General Public License v3.0](LICENSE) (AGPL-3.0), because it builds on Ultralytics YOLO, which is AGPL-3.0 licensed as well.
