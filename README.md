<div align="center">

# 🚦 Traffic Engineering Problems

**Python programs that solve classic traffic and transportation engineering problems: queues, speed and volume studies, traffic flow models, modal split, highway design, safety and economics.**

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white) ![Programs](https://img.shields.io/badge/programs-28-2ea44f) ![Topics](https://img.shields.io/badge/topic%20folders-12-blue) ![Updated](https://img.shields.io/badge/updated-22%20Dec%202026-orange)

</div>

## 👋 About

Each topic lives in its **own folder**, with its programs, sample inputs, sample outputs and graphs, and a README explaining how each program works. Pick a topic below to jump to its folder.

This repository has 12 folders as of 22nd December 2026.

## 🧭 Browse by topic

| | Topic | What's inside | Programs |
|:-:|---|---|:-:|
| 🚧 | [**Cordon Count Study**](./Cordon-Count-Study) | Vehicles entering and leaving an area, and how many are inside | 1 |
| 🛣️ | [**Curve Fitting for Highways**](./Curve-Fitting-for-Highways) | Vertical curves and superelevation for highway alignment | 2 |
| 💰 | [**Highway Economics**](./Highway-Economics) | Cost benefit analysis and Net Present Value of highway projects | 1 |
| 📊 | [**LOS Estimation of Multilane Highways**](./LOS-Estimation-of-Multilane-Highways) | Level of Service A to F using the HCM 1994 method | 2 |
| 🚌 | [**Modal Split Analysis**](./Modal-Split-Analysis) | Multinomial logit models for choosing between modes | 3 |
| 🗺️ | [**Network Study Plans**](./Network-Study-Plans) | Expanding short coverage counts using control stations | 4 |
| ⏳ | [**Queuing Analysis**](./Queuing-Analysis) | D/D/1, M/D/1, M/M/1 and M/M/N queues | 5 |
| 🏎️ | [**Speed Studies**](./Speed-Studies) | Spot speed statistics, space and time mean speed | 2 |
| 🚗 | [**Traffic Flow Parameters**](./Traffic-Flow-Parameters) | Variation factors and speed density models | 4 |
| 🦺 | [**Traffic Safety Analysis**](./Traffic-Safety-Analysis) | Crash prediction and safe stopping distance | 2 |
| 📈 | [**Traffic Volume Studies**](./Traffic-Volume-Studies) | ADT, AADT and how volume varies through the year | 1 |
| 🔀 | [**Trip Distribution**](./Trip-Distribution) | Distributing trips between zones with the gravity model | 1 |

## 📚 All programs

### 🚧 [Cordon Count Study](./Cordon-Count-Study)

[**Vehicle Accumulation in a Cordon Area**](./Cordon-Count-Study/Accumulation_Computations_for_an_Illustrative_Cordon_Study.py): Accumulation of vehicles inside a cordon over time, with a plot

### 🛣️ [Curve Fitting for Highways](./Curve-Fitting-for-Highways)

- [**Parabolic Vertical Curves**](./Curve-Fitting-for-Highways/Parabolic_Curves_Computation_For_Vertical_Alignment_on_Highways.py): K value, offsets and the high or low point of a vertical curve
- [**Superelevation for a Highway Curve (IRC:73-2023)**](./Curve-Fitting-for-Highways/Super_Elevation_Estimation_for_Highway_Curve.py): Required superelevation, side friction check and safe speed

### 💰 [Highway Economics](./Highway-Economics)

[**Cost Benefit Analysis of a Highway Project**](./Highway-Economics/Economic_Appraisal_of_Highway_Project_using_Cost_Benefit_Analysis.py): NPV from accident, operating cost and travel time savings

### 📊 [LOS Estimation of Multilane Highways](./LOS-Estimation-of-Multilane-Highways)

- [**LOS Under Ideal Conditions**](./LOS-Estimation-of-Multilane-Highways/LOS_Estimation_Under_Ideal_Conditions_using_the_method_prescribed_by_Transportation_Research_Board_for_Multilane_Highways.py): LOS from the volume to capacity ratio
- [**LOS Under Non Ideal Conditions**](./LOS-Estimation-of-Multilane-Highways/LOS_Estimation_Under_Non_Ideal_Conditions_using_the_method_prescribed_by_Transportation_Research_Board_for_Multilane_Highways.py): LOS with lane width, clearance, heavy vehicle and environment corrections

### 🚌 [Modal Split Analysis](./Modal-Split-Analysis)

- [**Modal Split using the Multinomial Logit Model**](./Modal-Split-Analysis/Use_of_Multinomial_Logit_Model_for_the_Estimation_of_Modal_Split.py): Mode shares and commuters per mode from cost and time
- [**Modal Split from Travel Cost and In / Out of Vehicle Time**](./Modal-Split-Analysis/Modal_Split_based_on_Travel_expenses_and_Time_in_and_out_of_vehicle.py): Mode shares, ridership and vehicle counts from in and out of vehicle time
- [**Change in Modal Split after an Infrastructure Change**](./Modal-Split-Analysis/Predicting_Change_in_Modal_Split_due_to_a_new_contribution.py): Ridership before and after a mode is added or removed

### 🗺️ [Network Study Plans](./Network-Study-Plans)

- [**One Day Network Study Plan**](./Network-Study-Plans/One_Day_Network_Study_Plan.py): n-hour and peak hour volumes from one day of counts
- [**Multiday Network Study Plan**](./Network-Study-Plans/Multiday_Network_Study_Plan.py): Day to day adjustment factors across several days
- [**Multiple Slots in Multiple Days Network Study Plan**](./Network-Study-Plans/Multiple_Slots_in_Multiple_Days_Network_Study_Plan.py): Slot expansion combined with daily adjustment factors
- [**Origin Destination Matrix Balancing (Furness Method)**](./Network-Study-Plans/Specialized_Intersection_Counting_Studies_Using_Origin_and_Destination_Data.py): Balances an O-D trip matrix to forecast totals

### ⏳ [Queuing Analysis](./Queuing-Analysis)

- [**D/D/1 Queuing Model**](./Queuing-Analysis/D_D_1_Queuing_Model.py): Delay, queue length and dissipation time with cumulative curves
- [**Deterministic Queuing Analysis over Time Intervals**](./Queuing-Analysis/Deterministic_Queuing_Analysis.py): Queue size interval by interval, from manual input or a file
- [**M/D/1 Queuing Model**](./Queuing-Analysis/M_D_1_Queuing_Model.py): Random arrivals, fixed service, one server
- [**M/M/1 Queuing Model**](./Queuing-Analysis/M_M_1_Queuing_Model.py): Random arrivals, random service, one server
- [**M/M/N Queuing Model**](./Queuing-Analysis/M_M_N_Queuing_Model.py): Random arrivals, random service, N servers

### 🏎️ [Speed Studies](./Speed-Studies)

- [**Spot Speed Data Collection and Analysis**](./Speed-Studies/Spot_Speed_Data_Collection_and_Analysis.py): Speed distribution, percentiles and a chi square normality test
- [**Space Mean Speed and Time Mean Speed**](./Speed-Studies/Space_and_Time_Mean_Speed.py): Reusable functions for the two mean speeds

### 🚗 [Traffic Flow Parameters](./Traffic-Flow-Parameters)

- [**Daily and Monthly Variation Factors**](./Traffic-Flow-Parameters/Calibration_and_graph_of_Daily_and_Monthly_Variation_Factors.py): Daily and monthly factors, AADT and annual VKT
- [**Greenshields' Model (linear)**](./Traffic-Flow-Parameters/Greenshields_Model.py): Linear speed density model and capacity
- [**Greenberg's Model (logarithmic)**](./Traffic-Flow-Parameters/Greenberg_Model.py): Logarithmic speed density model and capacity
- [**Underwood's Model (exponential)**](./Traffic-Flow-Parameters/Underwood_Model.py): Exponential speed density model and capacity

### 🦺 [Traffic Safety Analysis](./Traffic-Safety-Analysis)

- [**Crash Prediction at a Four Leg Signalized Intersection**](./Traffic-Safety-Analysis/Traffic_Safety_Analysis_at_a_4_signal_intersection.py): Predicted crashes per year using the HSM 1st Edition (2010) method
- [**Safe Stopping Distance (SSD)**](./Traffic-Safety-Analysis/Safe_Stopping_Distance_SSD.py): Stopping distance between two vehicles across many cases

### 📈 [Traffic Volume Studies](./Traffic-Volume-Studies)

[**Daily Volume Parameters**](./Traffic-Volume-Studies/Illustration_of_Daily_Volume_Parameters.py): Monthly ADT and AWDT, annual AADT, with plots

### 🔀 [Trip Distribution](./Trip-Distribution)

[**Gravity Model**](./Trip-Distribution/Gravity_Model.py): Trips from one origin to every other zone

## ⚙️ Getting started

Clone the repository, go to the folder of the topic you need (swap in any folder name from the table above), install the packages listed in that folder's README, and run a program:

```bash
git clone https://github.com/shreyanspeaking-arch/Traffic-Engineering-Problems.git
cd Traffic-Engineering-Problems/Queuing-Analysis
pip install pandas numpy sympy matplotlib openpyxl
python M_M_1_Queuing_Model.py
```

To install the packages for every program at once, run `pip install -r requirements.txt` from the main folder instead.

Every program is interactive: it asks for its inputs one at a time in the terminal. Run each program from inside its own folder, because some of them read data tables stored next to them.

## 📝 About the sample data

- Most or all of the sample input `.csv` files are **AI generated**. Some contain random but realistic data for testing a program; others were created from photos of printed tables in sample problems from textbooks.
- Several tables are standards from sources such as the Transportation Research Board (TRB) and AASHTO, for example the crash analysis factors used in the Traffic Safety Analysis folder.
- Sample outputs are mostly `.xlsx` files named `output<no>.xlsx`; graphs made with `matplotlib` are saved as `.png`. The commit message of each output file says which program and input created it.

## 📄 License

Released under the [MIT License](./LICENSE).
