Welcome to the SDNTest wiki!
This is a test for the SDN-Wiki
Specification

h2. Must have

h3. Functional

|ID|Name|Description|
|FR_001| Microkernel | A library which can be used by modules to communicate with each other and with switches.|
|FR_002| Module Registry | The Microkernel collects and offers to modules information about all available modules and switches.|
|FR_003| Module Infrastructure| The Microkernel offers infrastructure for basic module functionalities such as module lifecycle (see 3.1.3 Modules)|
|FR_004| ZSDN Commons| A library in addition to the Microkernel to offer easier access to the system (like message encoding and decoding).|
|FR_005| OpenFlow Library| In the ZSDN Commons library an OpenFlow library will be integrated (see 3.1.5).|
|FR_006| Switch Adapter| An adapter bridging between a conventional OpenFlow switch and the ZeroMQ message bus (see 3.1.5).|
|FR_007| Supported OpenFlow| ZeroSDN will support a subset of OpenFlow 1.3|
|FR_008| Message Bus| All modules and switch adapters will be connected using a ZeroMQ based message bus.|
|FR_009| Basic Modules| A few basic modules will be implemented to offer basic functionalities such as network discovery and flow install/modify/delete.|
|FR_010| Message Header | All messages must have a header to allow identification of the message type and format |
|FR_011| Message Chaining| It must be possible that modules publish received events again to allow message chaining |

h3. Nonfunctional

|ID|Name|Description|
|NR_001| Performance | The implementation will be light weight to run even on a Raspberry Pi2. On a quad core system of fourth i7 CPU generation ZeroSDN should be able to process 50.000 messages per second. |
|NR_002 | Flexibility| ZeroSDNs modular architecture allows easy reconfiguration of the system and creation of new module types.|
|NR_003 | Build environment | The used build system is CMake. |
|NR_004 |  Configuration Management |  For configuration management purpose the open source tool Git should be used|
|NR_005 | CI|  To guarantee the high quality and correct behavior of the product, Modern Software Practices like continuous integration should be applied. For this purpose the open source continuous integration tool Jenkins should be used.|
|NR_006 | Unit testing| To guarantee the high quality and correct behavior of the product, continuous validation throughout the life cycle should be assured. For this purpose unit and integration testing with CppUnit respectively with mininet should be automated and integrated in the Jenkins environment.|
|-NR_007- | Gerrit| To guarantee high valuable software in short cycles and ensure reliable software releases, continuous delivery should be applied, for this purpose the open source tool Gerrit should be integrated in the Jenkins environment.|
|NR_008 | Redmine| For a better coordination and transparency we decided to use a ticket system (Redmine). Also in Redmine we had created a knowledge base to save our research results.|

h3. Target Environment

ZeroSDN will be designed for two target environments:
* Raspberry Pi 2 (Model B) with the following setup was chosen:
** CPU: 900MHz quad-core ARM Cortex-A7
** RAM: 1GB
** Raspian OS
* Ubuntu 14.04 LTS with the following setup was chosen:
** CPU: x86 64bit CPU
** RAM: >2GB

The project with its modules will be tested against Open vSwitches.
The main components of the system will be developed using C++ for Linux.