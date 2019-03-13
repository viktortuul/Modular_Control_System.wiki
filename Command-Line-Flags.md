### Flag descriptions

#### HMI
control_ep=&lt;IP&gt;:&lt;Port&gt;
channel_controller=&lt;IP&gt;:&lt;Port&gt;

#### Control
gui_ep=&lt;IP&gt;:&lt;Port&gt;
plant_ep=&lt;IP&gt;:&lt;Port&gt;
channel_gui=&lt;IP&gt;:&lt;Port&gt;
channel_controller=&lt;IP&gt;:&lt;Port&gt;

### Plant
control_ep=&lt;IP&gt;:&lt;Port&gt;
channel_controller=&lt;IP&gt;:&lt;Port&gt;


#### Channel
port_receive=&lt;Port&gt;
markov=90:98
bernoulli=90

#### controller
controller=&lt;controller type&gt;

PID_normal
PID_plus
PID_suppress

#### log
The log argument enables or disables logging for the Control and Plant modules. When the modules are running with `log=true`, each packet sent by the Control module and each packed received by the Plant module are logged in separate log files. They can then be used by the Matlab script **compare_logs.m** to analyze eventual packet drops between the modules.

true
false

#### model
Currently, two models of physical processes are available:
- `dwt` A single-output single-input (SISO) double water tank system.
- `qwt` A multi-input multi-output (MIMO) quad water tank system with coupling between the inputs and outputs.

##### dwt 
model=<process type>:<top tank area>:<top tank outlet area>:<bottom tank area>:<bottom tank outlet area>:<measurement noise std>

##### qwt
model=<process type>:<top tank area>:<top tank outlet area>:<bottom tank area>:<bottom tank outlet area>:<measurement noise std>
