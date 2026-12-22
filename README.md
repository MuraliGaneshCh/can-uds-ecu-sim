# CAN UDS ECU Simulator

A learning project in C: a simulated ECU and diagnostic tester communicating over virtual CAN (SocketCAN) on Linux.

**Status:** in progress

**Planned:** FreeRTOS tasks, UDS services (0x22, 0x19, 0x14) over ISO-TP, fault handling and tests.

## Setup (Ubuntu)

```bash
# tools to watch and send CAN frames
sudo apt install can-utils

# loads support for a virtual CAN bus
sudo modprobe vcan

# loads ISO-TP, which splits messages longer than 8 bytes into several frames
sudo modprobe can-isotp

# creates the virtual bus, switches it on and checks it's there
sudo ip link add dev vcan0 type vcan
sudo ip link set up vcan0
ip link show vcan0
```

## Verification

In terminal 1, listen on the bus:

```bash
candump vcan0
```

In terminal 2, send a frame:

```bash
cansend vcan0 123#1122334455667788
```

Expected output in terminal 1:

```
vcan0  123   [8]  11 22 33 44 55 66 77 88
```
