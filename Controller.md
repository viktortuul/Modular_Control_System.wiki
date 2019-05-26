This page specifies how controllers are created and triggered, thus showing how new controllers could be added.

### Files
- **ControlModule.cs** (The main module responsible for communication with other modules and controller management)
- **PID.cs** (A class containing different types of PID-controllers)

### How a new PID-controller is added
The list `PIDList` in *ControlModule.cs* stores the created PID-controllers. Upon receiving a packet from the *Plant* module with the tag `yc` that has not been received before, a new PID is initialized according to  

```C#
PIDList.Add(new PID(controller_type, u_saturation));
```
Note: A message with the tag `yc` refers to a sensor measurement from a controlled state, thus a new controller is initialized.

### How the PID-controllers are updated
A call on the method
```C#
UpdateControllers(List<PID> PIDList, string flag)
```
updates the controllers. The `flag` parameter is used to specify what operations should be performed on the controllers. For example, when receiving a packet from the *HMI* module, the method is called with
```C#
UpdateControllers(PIDList, flag : "HMI");
```
which results in that the PID-parameters are updated. On the other hand, when a packet is received by the *Plant* module containing a new sensor measurement, it is called with
```C#
UpdateControllers(PIDList, flag : "plant");
```
which results in that the control signal value is updated.

### How a PID-controller is triggered
The following method (located in *PID.cs*) is called to calculate a new control signal:
```C#
ComputeControlSignal(double r, double y, bool new_actuator_flag, double actuator_position)
```
The `controller_type` parameter stored in the PID object ensures that the correct PID-algorithm is triggered.