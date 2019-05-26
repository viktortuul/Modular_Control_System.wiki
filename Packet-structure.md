This page describes the structure of the packets that are sent between the modules, as well as how they are parsed upon reception.

### Structure
A message is made up of a `string`, e.g. `string message = "";`. The components that make up a message are pairs of *keys* and *values*. 

A *key* could for example be `time` (time stamp), `yc1` (sensor measurement), or `u1` (control signal). A *value* could be `2.43525` (a sensor measurement value)

The message could be 

```
time_2018-11-19 09:08:07.477#u1_2.432134#yc1_6.5350604
```
The `_` and `#` characters in the message are used as delimiters so that the message can be parsed upon reception at the end-point module.

See [this](https://github.com/viktortuul/Modular_Control_System/blob/1c46e3bbadf4303d3ec656b62a13aab21c3ed863/Controller/Controller/ControlModule.cs#L209-L228) file to see how a message could be constructed.

### Parsing
The 
```C#
ParseReceivedMessage(string message)
```
method parses a received message (e.g. [this](https://github.com/viktortuul/Modular_Control_System/blob/1c46e3bbadf4303d3ec656b62a13aab21c3ed863/Controller/Controller/ControlModule.cs#L230-L268) file). It will first split the whole message by the `#` delimiter
```C#
string[] container = text.Split('#');
```
and each item will be split again with the `_` delimiter
```C#
foreach (string item in container)
{
    string[] subitem = item.Split('_');
    string key = subitem[0]; // e.g. time, yo1, yc1, uc1
    string value = subitem[1]; // e.g. 0.2124234

    ...
```

In this way, we can identify that e.g. a sensor measurement `yc1` has the value `0.2124234`. One typical operation is to register the received value in the respective key, done automatically with the following command:

```C#
received_packets[key].InsertData(time, value);
```
It is then straight forward to query the latest received sensor measurement and control signals with the commands
```C#
double latest_measurement = Convert.ToDouble(received_packets["yc1"].GetLastValue());
double latest_control_signal = Convert.ToDouble(received_packets["u1"].GetLastValue());
```
See [here](https://github.com/viktortuul/Modular_Control_System/blob/1c46e3bbadf4303d3ec656b62a13aab21c3ed863/Controller/Controller/ControlModule.cs#L301-L303) for an example.