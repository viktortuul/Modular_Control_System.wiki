The modules are executed through the command prompt. Examples on how to execute the modules are presented below. For an overview of which command line flags that are available for each module, visit the [Command Line Flags](https://github.com/viktortuul/Modular_Control_System/wiki/Command-Line-Flags) page.

### With or without the Channel module
This tutorial assumes that the Channel module is being used. However, as stated in the introduction, it is possible to run the modules without the Channel module, but in that case integrity attacks and simulated DoS attacks are not possible, and the packets are directly sent between the modules.

When executing the modules without the Channel module in mind, simply leave out the following command line arguments:
- `channel_gui=IP:Port`
- `channel_plant=IP:Port`

### HMI
If using the Channel module, the IP address and port of the Channel module between the HMI and Control module must be specified, e.g.
```
Start HMI.exe channel_plant=127.0.0.1:8111
```
The ```IP:port``` pair of the Control module(s) are specified in the GUI.

### Control
When executing the Control module, the IP:port pairs for both Channel modules (briding to the HMI and Plant respectively) must be specified, e.g. `channel_gui=127.0.0.1:8111` and `channel_plant=127.0.0.1:8222`.

Furthermore the end-points of the HMI and Plant modules must be specified, e.g. `gui_ep=127.0.0.1:8100:8200` and `plant_ep=127.0.0.1:8300:8400`, where the second port entry denotes to receiving port on the Control module.

The controller type and logging flag must also be specified, e.g. `controller=PID_normal`

Below is an example of how the Controller module can be executed.
```
Start Controller.exe gui_ep=127.0.0.1:8100:8200 plant_ep=127.0.0.1:8300:8400 channel_gui=127.0.0.1:8111 channel_plant=127.0.0.1:8222 controller=PID_normal
```

### Plant
When executing the Plant module, three arguments are required in total when using the Channel module. Firstly, the Control module end-point must be specified, along with the Channel module IP:port pair, e.g. `controller_ep=127.0.0.1:8400:8300` and `channel_controller=127.0.0.1:8222` respectively. Furthermore, the parameters for the simulated physical model must be specified, e.g. `model=dwt:5,0:0,3:5,0:0,2:0,00001`. The model argument syntax is the following: `model=<process type>:<top tank area>:<top tank outlet area>:<bottom tank area>:<bottom tank outlet area>:<measurement noise std>`.

Below is an example of how the Plant module can be executed.
```
Start Model_GUI.exe controller_ep=127.0.0.1:8400:8300 channel_controller=127.0.0.1:8222 model=dwt:5,0:0,3:5,0:0,2:0,00001
```

### Channel
When executing the Channel module the receiving port must be specified. Optionally, drop-out parameters for the Markov or Bernoulli model can be specified.

Below are two examples of how the Channel module can be executed.
```
Start Channel_GUI.exe port_receive=8111 markov=90:98
Start Channel_GUI.exe port_receive=8111 bernoulli=80
```

The Markov argument syntax is the following: `markov=<P(pass->pass)>:P(drop->drop)`, that is, the state transition probabilities where **pass** and **drop** denote the packet pass and drop states. The Bernoulli argument syntax is `bernoulli=P(pass)`, that is, the independent packet pass probability. 

### Batch execution
If multiple modules are executed on the same machine, they can be executed in batch by running a **.bat** file with e.g. the following contents:

```
Start HMI.exe channel_controller=127.0.0.1:8111
Start Controller.exe gui_ep=127.0.0.1:8100:8200 plant_ep=127.0.0.1:8300:8400 channel_gui=127.0.0.1:8111 channel_plant=127.0.0.1:8222 controller=PID_normal log=false
Start Model_GUI.exe controller_ep=127.0.0.1:8400:8300 channel_controller=127.0.0.1:8222 model=dwt:5,0:0,3:5,0:0,2:0,00001 log=false
Start Channel_GUI.exe port_receive=8111 bernoulli=90
Start Channel_GUI.exe port_receive=8222 markov=80:98
```