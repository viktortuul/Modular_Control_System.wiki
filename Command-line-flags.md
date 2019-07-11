This page contains a specification of available command line flags when executing each module.

### Editing and adding new arguments
Command line arguments can be edited and added in the following parts of the code for each module:
- [HMI](https://github.com/viktortuul/Modular_Control_System/blob/1c46e3bbadf4303d3ec656b62a13aab21c3ed863/HMI/HMI/HMI.cs#L291-L320)
- [Control](https://github.com/viktortuul/Modular_Control_System/blob/1c46e3bbadf4303d3ec656b62a13aab21c3ed863/Controller/Controller/ControlModule.cs#L347-L388)
- [Plant](https://github.com/viktortuul/Modular_Control_System/blob/1c46e3bbadf4303d3ec656b62a13aab21c3ed863/Model_GUI/Model_GUI/ModelGUI.cs#L329-L391)
- [Channel](https://github.com/viktortuul/Modular_Control_System/blob/1c46e3bbadf4303d3ec656b62a13aab21c3ed863/Channel_GUI/Channel_GUI/ChannelGUI.cs#L267-L299)

The parsing of the command line arguments is performed according to [this](https://github.com/viktortuul/Modular_Control_System/blob/1c46e3bbadf4303d3ec656b62a13aab21c3ed863/GlobalComponents/GlobalComponents/GlobalComponents.cs#L171-L202) procedure.

### HMI
##### Optional
```C#
channel_controller=<IP>:<Port>  // required if a channel module is used between the HMI and Control modules
pid_params=<Kp>:<Ki>:<Kd>       // default PID parameters
```
### Control
##### Required
```C#
hmi_ep=<IP>:<Port>
plant_ep=<IP>:<Port>
controller=<controller type>    // {PID_normal, PID_plus, PID_suppress}
control_range=<min>:<max>
```
##### Optional
```C#
channel_hmi=<IP>:<Port>         // required if a channel module is used between the HMI and Control modules
channel_plant=<IP>:<Port>       // required if a channel module is used between the Control and Plant modules
log=<mode>                      // {true, false}
```
 
### Plant
##### Required
```C#
controller_ep=<IP>:<Port>
model=<model type>:<model parameters>

// if <model type> == dwt then <model parameters> = <top tank area>:<top tank outlet area>:<bottom tank area>:<bottom tank outlet area>:<measurement noise std>
// if <model type> == qwt then <model parameters> = <top tank area>:<top tank outlet area>:<bottom tank area>:<bottom tank outlet area>:<measurement noise std>

```
##### Optional
```C#
channel_controller=<IP>:<Port>
log=<mode>                     // {true, false}
log_file_name=<label>          // the label is added to the default log text file name
```
##### Specification
Currently, two models of physical processes are available:
- `dwt` A single-output single-input (SISO) double water tank system.
- `qwt` A multi-input multi-output (MIMO) quad water tank system with coupling between the inputs and outputs.

### Channel
##### Required
```C#
port_receive=<Port>                  // the channel modules listens on packets sent from any IP on this port
```
##### Optional
A default drop-out model can be specified by entering either of the models below
```C#
markov=P(pass->pass):<P(drop->drop)> // markov chain drop-out model
bernoulli=<P(pass)>                  // bernoulli drop-out model
```

## Flag descriptions
#### log
The log argument enables or disables logging for the Control and Plant modules. When the modules are running with `log=true`, each packet sent by the Control module and each packet received by the Plant module is logged in separate log files. They can then be used by the Matlab script [plot_log_single.m](https://github.com/viktortuul/Modular_Control_System/blob/master/Matlab/Plotting/plot_log_single.m) or [plot_log_multi.m](https://github.com/viktortuul/Modular_Control_System/blob/master/Matlab/Plotting/plot_log_multi.m) to analyze the data.

