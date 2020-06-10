Protocols are generated using YAML. The messaging structure is made up 4 entity types:

* Field
* Packet
* Val
* Struct
* Sim

## Fields
 A field is a data object within a packet. These can be expressed either as nested yaml, or an inline dictionary

**Example fields:**

```yaml
fields:
  - sensorA: { type: int16 ,desc: Value of Sensor A}
  - sensorB:
      type: int
      format: hex
      desc: Value of Sensor B

  - sensorsC_Z:
      type: int*24
      desc: Values for remaining 24 sensors
```
> **type**: The data type for the field. \*n indicates it is an array with a max size of n <br/>
> **format**: (optional)  This sets the display format used for the toString and toJsonString methods [ hex , dec , assci ]  <br/>
> **desc**: (optional)  The description of the field. This is used to create the documentation  <br/>

<br/>

**Fields can be nested into 'Field Groups' for convenience**
```yaml
fields:
  - header:
      - src: {type: uint16, desc: Address of node sending message }
      - dst: {type: uint16, desc: Address of node to receive message }
```
> **Note** these will be added to the packet as regular fields. The grouping is just for convenience

## Packets
A Packet describes an entire message and is made up of fields

example Packet:

```yaml
packets:
  - Data:
      desc: contains data from a sensor
      fields:
        - header
        - sensorA
        - sensorB
        - sensorName
```

> **name**: The name of the packet <br/>
> **desc**: (optional)  description of the packet for documentation <br/>
> **response**: (optional) name of the packet type expected in response to this message (if any)

within the packet we reference Fields which have already been declared in the Fields section. these references contain 3 attributes:

> **name**: The name of the field<br/>
> **req**: (optional)  makes the field a requirement for this packet type <br/>
> **desc**: (optional) description of this field for this packet type, will override fields description in the documentation for this packet type only

## Val
Val entities are used for defining options in **enum** and **flags** fields.

```yaml
fields:
  - cmd:
      type: enum
      format: hex
      desc: command byte for controlling node
      vals:
        - led_ON: { desc: turns on led}
        - led_OFF: { desc: turns off led}
        - reset: { desc: resets device }
```

In this example an enum is used to set up some predefined options for the **cmd** field. enums are created with sequential values starting at 0. a **flags** field is defined in the same way, but instead of sequential numbers, it shifts bits to the left, to create a group of individually set-able flags.

## Struct
Structs are meant to store a model of an object locally. at the low level structs are essentially the same thing as packets in that they are a collection of fields. The only real difference is the name, and how they are documented.

>The purpose of structs is they make it easy to manage remote object(s). poly_packet_copy(dst,src) copies all mutual fields from src to dst, so using a single line in the handlers for the get/set packets gives us a remotely configurable node

```yaml
structs:

  - Node:
      desc: struct for modeling node
      field:
        - sensorA
        - sensorB
        - sensorName
```
<br>

### Example of Struct usage:

```c

sp_struct_t thisNode; //must be initialized with sp_struct_build(&thisNode, SP_STRUCT_NODE);

HandlerStatus_e sp_Data_handler(sp_packet_t* sp_data)
{

  sp_packet_copy(&thisNode, sp_data); //update thisNode from incoming data packet

  return PACKET_HANDLED;
}

HandlerStatus_e sp_GetData_handler(sp_packet_t* sp_getData, sp_packet_t* sp_data)
{

  sp_packet_copy( sp_data, &thisNode);  //update data packet with fields from thisNode

  return PACKET_HANDLED;
}

## Sim
Sims are an experimental feature to simulate device behavior. They do not affect the way code is generated, they are only used when running the CLI tool. Sims allow you to create blocks of python script to execute when handling a packet. This provides flexibility for the user to:
* Display custom/calculated information based on packet data
* route packets to other interfaces 
* simulate values or responses for testing
* create full a test utility which verifies data in the packets

Until this is fully fleshed out and documented, I will just leave an example of a sim section for the tutorial project:

```yaml
###########################################################################################################
#                                   Sims                                                                  #
###########################################################################################################
sims:
  - default:
      # init signature is init(service): 
      # service has a blank dict called dataStore that can be used to store variables
      init: | 
        service.dataStore['deviceName'] = "testName"
        service.dataStore['temp'] = 2345
        service.dataStore['humidity'] = 5343
      
      #handlers fill out a function with the signature <name>_handler(service, req, resp): 
      # you can print out to the console with service.print(text)
      handlers:

        - whoAreYou: |
            resp.setField("deviceName", service.dataStore['deviceName']) 
            return resp
        
        - setName: |
            newName = req.getField('deviceName')
            service.dataStore['deviceName'] = newName
        
        - getData: |
            humJitter = random.randint(-100, 100)
            tempJitter = random.randint(-100,100)
            temp = service.dataStore['temp'] + tempJitter
            hum = service.dataStore['humidity'] + humJitter
            resp.setField('temp', temp)
            resp.setField('humidity', hum)
            service.dataStore['temp'] = temp 
            service.dataStore['humidity'] = hum 
```



```
