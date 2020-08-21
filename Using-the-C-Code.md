# Using Generated Code

This page explains how to use the service you created in [Generating C/C++ Code](https://github.com/up-rev/PolyPacket/wiki/Generating-C-Code)

## Initializing service

To initialize a service call the service_init function.

> note: all service functions are prepended with the service prefix to allow multiple services to co-exist

```c
sp_service_init(1, 8); //initialize the service with 1 interface, and a spool size of 8
```

This example initalizes the service with 1 interface. An **interface** is an abstract port into and out of the service. If your device needs to use the protocol on multiple hardware ports (Uart, TCP/IP, SPI, etc..) each one of these would have its own interface. 

The **Spool size** just determines how much memory the message spool (per interface) uses. With a size of 8, we can have 8 messages on the outgoing spool for each interface at a time. This really only comes into play when we are using auto-retries since packets stay on the spool until they are acknowledged or exceed the max-retry count. 

---

### Register Tx functions

For each interface we need to register a send function. This allows us the service to handle the actual sending so we can automate things like acknowledgements and retries. There are two types of send callbacks that can be registered:

```c
typedef HandlerStatus_e (*poly_tx_byte_callback)(uint8_t* data , int len);
typedef HandlerStatus_e (*poly_tx_packet_callback)(poly_packet_t* packet );
```

>The **poly_tx_byte_callback** will pass the packet as an array of COBS encoded bytes which can be sent directly over a serial connection. 

>The **poly_tx_packet_callback** will pass a reference to the packet itself which can be converted to JSON, or manipulated before sending.

```c
sp_service_register_tx_bytes(0, &uart_send ); // register sending function for raw bytes on interface 0

sp_service_register_tx_packet(0, &json_send ); // register sending function for entire packet on interface 0
```
once we have registered a callback for an interface, we can send messages to it using the quick send functions generated for the service.
```c
sp_sendGetData(0); // Sends a 'GetData' packet over interface 0 
```
---
## Feed the service

The underlying service is responsible for packing and parsing the data. So wherever you read bytes off of the hardware interface, just feed them to the service.

### Encoded Bytes
```c
void uart_rx_handler(uint8_t* data, int len)
{
  sp_service_feed(0, data, len); //feed the bytes to interface 0
}
```
From here the service will take care of parsing the data and dispatching messages to the proper message handler.


> note: If you are working with JSON packets see [Handling JSON packets](https://github.com/up-rev/PolyPacket/wiki/using-Json)



---
## Sending messages

The service creates one-liner functions for easily sending simple messages


Using the example protocol we can send a message to get data from a remote device on interface 0 with:
```c

sp_sendGetData(0); //send a 'GetData' packet over interface 0
```

for packet types with data fields, the datafields get turned into the arguments for the function
<br>|**Note: Only 'required' fields can be used as arguments**

```c
sp_sendData(0, 97, 98, "My Sensor name"); //send a 'Data' packet over interface 0
```

Occasionally you may need to send a packet , but do not want to use the quick-send functions. an example of this would be sending a packet that includes optional fields. This can be done by using the <prefix>_packet_build function:


```c
sp_packet_t msg;
sp_packet_build(&msg,SP_DATA_PACKET);
```

next we set fields in the message

```c
sp_setSensorA(msg,97 );
sp_setSensorName(msg,"my sensor");
```

```c
sp_send(0,&msg);
```

**IMPORTANT:** 
If you build a package, but do not send it, be sure to clean it!<br>
The safest practice is to just always clean it. There is no harm in cleaning a packet that has been sent. 
```c
sp_clean(&msg);
```

---

## Receive Handlers
The generated service creates a handler for each packet type, they are created with weak attributes, so they can be overridden by just declaring them again in our code. If you specify a response for a packet in the YAML, the service will initialize that packet and pass a reference to the handler. 

The handler can return the following statuses:

* **PACKET_HANDLED** - service will respond with the response packet (or an ack if none is specified)
* **PACKET_UNHANDLED** - packet will drop through to the **Default_handler**
* **PACKET_IGNORED** - packet will be ignored and skip the default handler



The following is our handler for 'SetData' type packets

```c
/**
  *@brief Handler for receiving GetData packets
  *@param GetData incoming GetData packet
  *@param Data Data packet to respond with
  *@return handling status
  */
HandlerStatus_e sp_GetData_handler(sp_packet_t* sp_GetData, sp_packet_t* sp_Data)
{
  //set the fields of the responese packet
  sp_setSensorA(sp_Data, 97);   
  sp_setSensorB(sp_Data, 98);
  sp_setSensorName(sp_Data, "My sensor");

  return PACKET_HANDLED;  //respond with response packet
}
```

## Process

The service is meant to be run on many platforms, so it does not have built in threading/tasking. For it to continue handling messages, we have to call its process function either in a thread/task or in our super-loop

```c
while(1)
{
  sp_service_process();
}
```
