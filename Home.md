Welcome to the YAMCS Wiki!

The Wiki is being written in parallel with the further software development, so please be patient and visit this page regularly to see updates.

### Overview

Yamcs is a software package for handling long term payload or spacecraft operations. The package consists of a server (Yamcs Server) for handling telemetry (TM) and telecommands (TC), and client applications for managing the server (Yamcs Monitor), accessing live and archived data (Archive Browser), and monitoring events (Event Viewer).

The core of Yamcs is Open Source under the GNU AFFERO [General Public License](http://www.gnu.org/licenses/agpl.html) (version 3)

The typical Yamcs deployment consists of:
* The yamcs-server connecting to a TM/TC frontend or to a simulator. The TM/TC frontend is the interface to the payload. It can be either a ground station during the operations or some EGSE equipment during the development.
* The data aquired from the TM/TC frontend is interpreted based on the Mission Database. The Mission Database can be as simple as an excel spreadsheet.
* Connected to Yamcs are a number of workstations which receive data and send commands. Together with the end-user applications, there can be other mission specific applications connected to Yamcs for performing mission planning, science data processing and various other tasks.

Yamcs uses an embedded key-value database for storing all the received TM and sent TC.

### Content:

[[Run Yamcs in development environment|Run-Yamcs-in-development-environment]]

[[Run Yamcs docker image|Run-Yamcs-docker-image]]

[[Yamcs development directions]]


[[REST API]]
