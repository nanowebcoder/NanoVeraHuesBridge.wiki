The VeraHuesBrdige library contains two core components:  SSDPService and a Websserver.  They are described here.

SSDPService:  This routine will attempt to listen on the Multicast UDP Ip and Ports provided to it in the configuration.  [Simple Service Discovery Protocol (SSDP) ](https://en.wikipedia.org/wiki/Simple_Service_Discovery_Protocol) allows the Amazon echo to discover the NanoHuesBridge, and with some magic, allows the service to poses as a Philips Hues device.  This service does a couple of things:
1. It listens on an IP address of the machine
1. It examines UDP broadcasts
1. If a UDP broadcast contains the SSDP discovery phrases, it will respond with a location of an XML file.  Echo will use that XML file to learn how to talk to the software.

