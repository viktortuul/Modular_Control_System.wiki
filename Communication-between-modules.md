This page covers the general procedure of sending and receiving packets between the modules. The classes and methods used for UDP communication are found in [Communication.cc](https://github.com/viktortuul/Modular_Control_System/blob/master/Communication/Communication/Communication.cs) and are used by each module.

### Sending packets
Each module has at least one *Sender* method that runs on its own thread. For example, the thread that sends packets to the Plant module from the Controller module ([see here](https://github.com/viktortuul/Modular_Control_System/blob/1c46e3bbadf4303d3ec656b62a13aab21c3ed863/Controller/Controller/ControlModule.cs#L128-L151)) is the following method:
```C#
static public void SenderPlant(string IP, int port)
```

Here `IP` and `port` refer to the end-point IP and port (of the Plant module in this case). A *Sender* object is initialized in the *SenderPlant* method and is specified with the end-point address:
```C#
Client Sender = new Client(IP, port);
```

A message is sent with the *Send()* method according to
```C#
Sender.Send(message);           
```

### Receiving packets
Similarly to the *Sender*, a packet *Listener* also runs on its own thread. The thread in the Control module that listens to packets sent from the Plant module ([see here](https://github.com/viktortuul/Modular_Control_System/blob/1c46e3bbadf4303d3ec656b62a13aab21c3ed863/Controller/Controller/ControlModule.cs#L153-L177)) is 
```C#
public static void ListenerPlant(string IP, int port)
```

The listener is initialized with
```C#
Server Listener = new Server(IP, port);
```
and the *Listen()* method waits for a new packet to be received
```C#
 Listener.Listen();
```
Upon receiving a new packet, it can be queried with the *getMessage()* method
```C#
Listener.getMessage()
```