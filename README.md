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

#running verification
#in terminal1
candump van0 
#in terminal2
cansend vcan0 123#11111111
cansend vcan0 123#1122334455667788
cansend vcan0 123#112233445566778899
cansend vcan0 7FF#01
cansend vcan0 800#01
#output
vcan0  123   [4]  DE AD BE EF
vcan0  123   [4]  11 11 11 11
vcan0  123   [8]  11 22 33 44 55 66 77 88
vcan0  123   [8]  11 22 33 44 55 66 77 88
vcan0  7FF   [1]  01
vcan0  000   [1]  01
