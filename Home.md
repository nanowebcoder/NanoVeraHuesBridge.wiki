Welcome to the NanoVeraHuesBridge wiki!

First off, the solution is divided into several projects:

**DeviceEditor** - This is a Windows desktop application that will configure the service (after its been installed and turned on).  It communicates with the service using a RESTful API (hats off to Armzilla!).

**NanoVeraHuesBridgeService** - This is the native Windows service which consumes the VeraHuesBridge library.

**VeraHuesBridge** - This project contains the core routine libraries.

**VeraHuesBridgeTester** - This is a Windows application that consumes the VeraHuesBridge routines and makes it easier to debug and test things.


Each solution will have its own page in the wiki.