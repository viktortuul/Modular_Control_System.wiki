This page contains a specification of available command line flags when executing each module.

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
The log argument enables or disables logging for the Control and Plant modules. When the modules are running with `log=true`, each packet sent by the Control module and each packet received by the Plant module is logged in separate log files. They can then be used by the Matlab script **compare_logs.m** or **plot_log.m** to analyze the data.

