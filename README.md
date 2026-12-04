# 707 Project

A semester-long analysis using the PhysioNet Challenge 2012 dataset.

## Checkpoint 1

### Installation

1.  **Clone the repo.**

    ``` bash
    git clone <https://github.com/sangbo1099/biostat707>

    cd biostat707
    ```

2.  Download the PhysioNet 2012 Challenge zip folder and import these 2 files:

    ```         
    data/set-a/<RecordID>.txt

    data/Outcomes-a.txt
    ```

3.  Run in terminal

    ``` bash

    pixi run --locked checkpoint1
    ```

## Checkpoint 2

### Installation

1. **Clone the repo again** (instructions above)

2. Run (from the repository root, with data/set-a/ and data/Outcomes-a.txt in place):

    ``` bash

    pixi run --locked checkpoint2
    ```

The output should be:

    ```
    output/checkpoint2.html (the report)
    
    output/cp2_final_model.rds
    
    output/cp2_oof_predictions.csv
    ```

Run time is about 5 minutes on my laptop.

## Checkpoint 3

### Installation

1. **Clone the repo again** (instructions above)

2. Run (from the repository root, with data/set-a/ and data/Outcomes-a.txt in place):

    ``` bash

    pixi run --locked checkpoint3
    ```

The output should be:

    ```
    output/checkpoint3.html (the report)
    
    output/cp3_predictions.csv
    ```

Run time is about 5 minutes on my laptop.