# Sending JSON packets

If you are working with json you can register a **poly_tx_packet_callback** and convert your packets to json strings for sending.


```c
HandlerStatus_e json_send(poly_packet_t* packet)
{
  char buf[256]; 
  int len;
  
  len = sp_print_json(packet, buf); //print json string to buffer
  some_tcp_function(buf, len);      //send json string out

  return PACKET_SENT;
}
```
<br>
after you initialize the service, register the callback:

```c
sp_service_register_tx_packet(0, &json_send ); // register sending function for entire packet on interface 0
```

Now when messages are sent out on interface 0, they will be converted to json strings and sent out with **some_tcp_function**.


# Handling JSON packets

For handling incoming json packets, there are two options. you can feed the json message to the service for normal handling or call the json handler to bypass the normal service queue. This option make it easy to use the service in synchronous tasks such as responding to an http request

### Async JSON
```c
void app_json_async_handler(char* strJson, int len)
{
  sp_service_feed_json(0,strJson, len);
}
```

#### Sync JSON
```c

void app_json_sync_handler(const char* strRequest, int len, char* strResp)
{
  HandlerStatus_e status;
  status = sp_handle_json(strRequest, len, strResp);
}
```