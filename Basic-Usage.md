This page covers the typical init flow for lwIP-CE on the TI-84+ CE: initializing the network stack, attaching a USB Ethernet adapter, obtaining an address, and doing basic network I/O.

# Architecture

* Lower layers are caller-agnostic
* Packet flow and state changes propagate upward through callbacks
* The Ethernet driver is designed to be single-threaded and callback-driven, avoiding concurrency complexity

# Complete lwIP flow within your program:

1. Initialize USB host support
2. Register the lwIP-CE USB event callback (so lwIP can react to device connect/disconnect)
3. Initialize lwIP
4. In main loop:
   1. Poll USB events
   2. Poll lwIP timeouts
   3. Handle your app's parsing of data.
5. Setdown:
   1. Send `close` on all open PCBs (protocol-level)
   2. Await ACK (where required), free all PCBs.
   3. Free all netifs
   4. Clean up USB driver
6. Exit program

# Sending and receiving traffic

You will typically interact with the protocol layer of lwIP in your programs (not the socket API). This is because we do not have a socket implementation for the device in NOSYS mode. 