# -TRAFFIC-LIGHT-CONTROLLER
| Current State |Next State Condition |Output|
S0 (Red)           S1                  Red ON
S1 (Yellow)        S2                  Yellow ON
S2 ( Green)        S0                  Green ON  

#Timing Table 
consider 5 cycle for each light
 Clock Cycle        Current State      Red    Yellow    Green
 0-4                  S0                1        0        0
 5-9                  S1                0        1        0
 10-14                S2                0        0       1
 15-19                S0                1        0        0
 20-24                S1                0        1        0
 25-29                S2                0         0        1
