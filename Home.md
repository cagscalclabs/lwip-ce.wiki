# About lwIP-CE

lwIP-CE brings practical TCP/IP networking to the TI-84 Plus CE by integrating a lightweight IP stack with USB-based Ethernet drivers designed for the calculator. It’s built for real hardware, predictable memory use, and a clean separation between layers.
Each layer is caller-agnostic and communicates upward through callbacks, keeping the system simple and deterministic.

# Platforms

Target device: TI-84 Plus CE family (eZ80-based)

Runtime environment: TI-OS programs using the CE toolchain ecosystem

# Intended Use

lwIP-CE is intended to cover the “useful everyday networking” set that fits the platform. It is built with the following protocols:

* IPv4/6
* TCP / UDP
* ICMP (e.g., ping)
* DHCP (typical “plug in and get an address” workflow)
* NTP (time sync use cases)
* DNS (if enabled in your build; some projects ship it as optional to save space/RAM)

# Getting Started

* Basic Usage
* Memory Management
* TLS Implementation
* Limitations & Tuning