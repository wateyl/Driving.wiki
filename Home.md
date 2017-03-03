# Exploration of driver adaptation under hazardous driving situations 

## Objective
To study drivers' reaction to a hazardous situation and identify the critical factors that are essential in avoiding a motor-vehicle crash

Aim 1: identify appropriate measures to quantify the urgency of an hazardous situation

Aim 2: identify appropriate measures to describe driver state that is critical to the cause of motor-vehicle crashes

Aim 3: build quantitative models to link situational urgency and driver state with the outcomes 

## Methods
### 1. Data set
* 100-car driving data

  |Types|Eye Glances|Time-Series|Narrative|
  |---|:---:|---|---|
  | Crashes  | yes  |  yes |  yes  |
  | Near-crashes  | yes  |  yes |  yes  |
  | BL (5000 epoches)  | yes  |   |  yes  |

* Crashes: NHTHSA EDR 12 seconds before a crash (alternative)
* CIREN: crash injury research engineering network (alternative)

### 2. Data Preparation
*  Merge eye glance and time series data 

*  Quantify the urgency of driving situation
 * range, range rate
 * identify the vehicle that is likely to crash with the subject vehicle
 * time-to-collision and time to closest approach
 * crash-avoidance maneuvers and timing 

*  Identify driver state

### 3. Build the models 

* to examine the effects of urgency and driver state on the outcomes (crashes or near-crashes)

* logistic regression model

target: crashes/near-crashes

exploratory variables: urgency of the situation and driver state

### 4. Narrative analysis and [literature review](https://github.com/wateyl/Driving/wiki/Literature-Review)

### 5. Simulation

to explore various outcomes by changing the value of the critical factors