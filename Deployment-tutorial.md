# Deployment - Testbed Evaluation of DoS Attack
This page shows how to replicate the results from a published short paper (`cite here`). The paper evaluates the performance of different types of PID-controllers under DoS attacks.

### Prerequisites
* A computer running Windows
* .NET framework installed (in order to be able to execute the .exe files)

## Experiment 1: Change in set-point
### Experiment Description
In this trial, three identical processes are initialized which are controlled by three different controller types (PID-, PIDplus-, and PIDsuppress-control).
Furthermore, Gilbert Elliott type DoS-attacks are conducted on the channel containing the measurement values, in order to evaluate how well the controllers can control the processes during DoS attacks. Specifically, the control performance after a set-point change is evaluated.

### Execution
1. OPTIONAL: Edit the [RUN_THREE_SIMULATED_PLANTS_SET_POINT_CHANGE.bat](https://github.com/viktortuul/Modular_Control_System/blob/master/RUN_FILES/report-deployment/RUN_THREE_SIMULATED_PLANTS_SET_POINT_CHANGE.bat) in a text editor.
2. OPTIONAL: Configure command-line arguments such as `markov=10:90`. It denotes the channel state transition probabilities (drop-out severity) and can be configured in this file, or directly in the Channel GUI.
3. Run the [RUN_THREE_SIMULATED_PLANTS_SET_POINT_CHANGE.bat](https://github.com/viktortuul/Modular_Control_System/blob/master/RUN_FILES/report-deployment/RUN_THREE_SIMULATED_PLANTS_SET_POINT_CHANGE.bat) script (executes all applications)
4. In the *HMI application*, click the `Enable communication` button three times (establishes a communication to each of the three controllers).
5. Select `Module2` (represents the PIDplus controller) in the `Control modules overview` group-box. Now, in the `PID settings` group-box, change the `Ki` value to 3.4 (this is the `T_reset` tuning parameter when using the PIDplus controller)
6. Change the `Reference set-point` value to e.g. 6.0.
7. Open up the *Channel GUI* window that has the `Listening port` text-box value `8222`.
8. All active communication channels are present in the `Channels` list. To apply packet drop-out, check the following boxes which are the channels that carry the measurement values from each of the three plants:
- 127.0.0.1 >> 127.0.0.1:8400
- 127.0.0.1 >> 127.0.0.1:8401
- 127.0.0.1 >> 127.0.0.1:8402
9. Change the `Reference set-point` value to e.g. 12.0.

### Expected Results
- When performing *Step 6*, the step responses should be almost identical as the controllers behave the same way during nominal operation.
- When performing *Step 9*, the step responses should differ, showing different degrees of oscillations and settling times.
- The PIDsuppres should exhibit the best behavior.

## Experiment 2: Influence of Measurement Noise
### Experiment Description
In this trial, three identical processes are initialized which are controlled by three different controller types (PID-, PIDplus-, and PIDsuppress-control).
Furthermore, Gilbert Elliott type DoS-attacks are conducted on the channel containing the measurement values, in order to evaluate how well the controllers can control the processes during DoS attacks. Specifically, the control performance when the measurement values are subject to noise is evaluated.


### Execution
1. OPTIONAL: Edit the [RUN_THREE_SIMULATED_PLANTS_MEASUREMENT_NOISE.bat](https://github.com/viktortuul/Modular_Control_System/blob/master/RUN_FILES/report-deployment/RUN_THREE_SIMULATED_PLANTS_MEASUREMENT_NOISE.bat) in a text editor.
2. OPTIONAL: Configure command-line arguments such as the `model=dwt:5,0:0,3:5,0:0,2:0,22` (the last `0,22` entry denotes the measurement noise standard deviation and can be changed). Furthermore, the `markov=10:90` argument denotes the channel state transition probabilities (drop-out severity) and can be configured in this file, or directly in the Channel GUI.
3. Run the [RUN_THREE_SIMULATED_PLANTS_MEASUREMENT_NOISE.bat](https://github.com/viktortuul/Modular_Control_System/blob/master/RUN_FILES/report-deployment/RUN_THREE_SIMULATED_PLANTS_MEASUREMENT_NOISE.bat) script (executes all applications)
4. In the *HMI application*, click the `Enable communication` button three times (establishes a communication to each of the three controllers).
5. Select `Module2` (represents the PIDplus controller) in the `Control modules overview` group-box. Now, in the `PID settings` group-box, change the `Ki` value to 3.4 (this is the `T_reset` tuning parameter when using the PIDplus controller)
6. Change the `Reference set-point` value to e.g. 6.0.
7. Open up the *Channel GUI* window that has the `Listening port` text-box value `8222`.
8. All active communication channels are present in the `Channels` list. To apply packet drop-out, check the following boxes which are the channels that carry the measurement values from each of the three plants:
- 127.0.0.1 >> 127.0.0.1:8400
- 127.0.0.1 >> 127.0.0.1:8401
- 127.0.0.1 >> 127.0.0.1:8402

### Expected Results
- When performing *Step 6*, the step responses should be almost identical as the controllers behave the same way during nominal operation.
- All three processes should settle to a steady-state.
- When performing *Step 8*, the packet drop-out in conjunction with the measurement noise fed into the controller should cause varying degrees of oscillations depending on the implemented PID-controller type.
- The PIDsuppres should exhibit the best behavior.

## Note
Due to the non-determinism in the drop-out, the step-response can differ between multiple trials. But the expected result is the PIDsuppress exhibit significantly better behavior than the time-triggered PID and PIDplus controllers over multiple trials.


