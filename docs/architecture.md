# Architecture

UE (UERANSIM) --radio (simulated)--> gNB (UERANSIM)
gNB --N2 / NGAP over SCTP--> AMF --> SMF --N4--> UPF --N6--> Internet
gNB --N3 / GTP-U tunnel--------------------------> UPF
AMF/SMF <--> AUSF/UDM/UDR <--> MongoDB (subscriber data)

Control plane: UE, gNB, AMF, SMF
User plane: UE, gNB, UPF, Internet
