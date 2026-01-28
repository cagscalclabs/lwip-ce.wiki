This page covers the typical init flow for lwIP-CE on the TI-84+ CE: initializing the network stack, attaching a USB Ethernet adapter, obtaining an address, and doing basic network I/O.

# Architecture

* Lower layers are caller-agnostic
* Packet flow and state changes propagate upward through callbacks
* The Ethernet driver is designed to be single-threaded and callback-driven, avoiding concurrency complexity

# General lwIP Setup, Usage, Teardown

1. Initialize custom memory subsystem
2. Initialize lwIP
3. Initialize USB host support with lwIP-CE USB event callback (so lwIP can react to device connect/disconnect)
4. In main loop:
   1. Poll USB events
   2. Poll lwIP timeouts
   3. Handle your app's parsing of data, UI elements, and input.
5. Setdown:
   1. Send `close` on all open PCBs (protocol-level)
   2. Await ACK (where required), free all PCBs.
   3. Free all netifs
   4. Clean up USB driver
6. Exit program

Here is an example of this in code.
```
if (!mem_init(1024*32, malloc, free, realloc))
    return false;
if (lwip_init(&conf) != ERR_OK)
    return false;
if (usb_Init(eth_usb_event_callback, NULL, NULL, USB_DEFAULT_INIT_FLAGS))
    return false;
bool network_active = true;
do {
    usb_HandleEvents();
    sys_check_timeouts();
    // process network IO
    // process GFX
    // process keypress/file access, etc
    if(EXIT_SIGNAL){
        // close all PCBs => await ACK if required
        // free netifs
        network_active = false;
    }
} while (network_active);
usb_Cleanup();
exit();
```
Obviously your real code will be much more complicated... setting network state through callback functions, checking state the in network_active loop. But you get the general idea.

# Sending and receiving traffic

You will typically interact with the protocol layer of lwIP via **protocol control blocks** (PCBs) in your programs. This platform doesn't have an architecture compatible with the built-in sockets API, so we cannot expose it. _Though, we may add a custom-built one if enough people ask for it._

NonGNU has published [fairly comprehensive documentation](https://www.nongnu.org/lwip/2_1_x/index.html) for lwIP. Rather than write up my own, I'll simply redirect all general API questions there (TLS API and specific port details will be elaborated on here, as they are custom).
