# can-uds-ecu-sim
# CAN UDS ECU Simulator  
A learning project in C: a simulated ECU and diagnostic tester communicating over virtual CAN (SocketCAN) on Linux.  
Status: in progress  
Planned: FreeRTOS tasks, UDS services (0x22, 0x19, 0x14) over ISO-TP, fault handling and tests.

## Setup (Ubuntu)
#bash
#watch and send can frames
sudo apt install can-utils
#loads support for virtual can bus
sudo modprobe vcan
#loads ISO-TP, which splits messages longer than 8bytes into several frames
sudo modprobe can-isotp
#creates virtual bus, adds it and checks its there
sudo ip link add dev vcan0 type vcan
sudo ip link set up vcan0


