Sendet man mit Calimero ein MemWrite, kommt auf Arduino-Seite erstmal das hier an:

```
ProgButton: 1
setProgrammingMode: 1
ProgButton: 0

Processing ...
--> KNX command answer
Repeated: 0
Priority: 0
Source: 1.1.1
Target Physical: 15.15.20
Routing Counter: 5
Payload Length: 1
Command: hex=1 bin=1
First Data Byte  hex=24	bin=100100
Checksum matches
Processing ... *DONE*

Processing ...
--> KNX command answer
Repeated: 1
Priority: 0
Source: 1.1.1
Target Physical: 15.15.20
Routing Counter: 5
Payload Length: 1
Command: hex=1 bin=1
First Data Byte  hex=4	bin=100
Checksum matches
Processing ... *DONE*

Processing ...
--> KNX command answer
Repeated: 1
Priority: 0
Source: 1.1.1
Target Physical: 15.15.20
Routing Counter: 5
Payload Length: 1
Command: hex=1 bin=1
First Data Byte  hex=4	bin=100
Checksum matches
Processing ... *DONE*

Processing ...
--> KNX command answer
Repeated: 1
Priority: 0
Source: 1.1.1
Target Physical: 15.15.20
Routing Counter: 5
Payload Length: 1
Command: hex=1 bin=1
First Data Byte  hex=4	bin=100
Checksum matches
Processing ... *DONE*

Processing ...
KNX_COMMAND_ESCAPE
KNX_EXT_COMMAND_PROP_READ
Repeated: 0
Priority: 3
Source: 1.1.1
Target Physical: 15.15.20
Routing Counter: 5
Payload Length: 6
Command: hex=F bin=1111
First Data Byte  hex=15	bin=10101
Data Byte 2      hex=0	bin=0
Data Byte 3      hex=38	bin=111000
Data Byte 4      hex=10	bin=10000
Data Byte 5      hex=1	bin=1
Checksum matches
Processing ... *DONE*

Processing ...
KNX_COMMAND_ESCAPE
KNX_EXT_COMMAND_PROP_READ
Repeated: 0
Priority: 3
Source: 1.1.1
Target Physical: 15.15.20
Routing Counter: 5
Payload Length: 6
Command: hex=F bin=1111
First Data Byte  hex=15	bin=10101
Data Byte 2      hex=0	bin=0
Data Byte 3      hex=38	bin=111000
Data Byte 4      hex=10	bin=10000
Data Byte 5      hex=1	bin=1
Checksum matches
Processing ... *DONE*

Processing ...
KNX_COMMAND_ESCAPE
KNX_EXT_COMMAND_PROP_READ
Repeated: 0
Priority: 3
Source: 1.1.1
Target Physical: 15.15.20
Routing Counter: 5
Payload Length: 6
Command: hex=F bin=1111
First Data Byte  hex=15	bin=10101
Data Byte 2      hex=0	bin=0
Data Byte 3      hex=38	bin=111000
Data Byte 4      hex=10	bin=10000
Data Byte 5      hex=1	bin=1
Checksum matches
Processing ... *DONE*

Processing ...
KNX_COMMAND_ESCAPE
KNX_EXT_COMMAND_PROP_READ
Repeated: 0
Priority: 3
Source: 1.1.1
Target Physical: 15.15.20
Routing Counter: 5
Payload Length: 6
Command: hex=F bin=1111
First Data Byte  hex=15	bin=10101
Data Byte 2      hex=0	bin=0
Data Byte 3      hex=38	bin=111000
Data Byte 4      hex=10	bin=10000
Data Byte 5      hex=1	bin=1
Checksum matches
Processing ... *DONE*

Processing ...
KNX_COMMAND_INDIVIDUAL_ADDR_REQUEST
Repeated: 0
Priority: 0
Source: 1.1.1
Target Physical: 15.15.20
Routing Counter: 5
Payload Length: 1
Command: hex=5 bin=101
First Data Byte  hex=25	bin=100101
Checksum matches
Processing ... *DONE*

Processing ...
KNX_COMMAND_INDIVIDUAL_ADDR_REQUEST
Repeated: 1
Priority: 0
Source: 1.1.1
Target Physical: 15.15.20
Routing Counter: 5
Payload Length: 1
Command: hex=5 bin=101
First Data Byte  hex=5	bin=101
Checksum matches
Processing ... *DONE*

Processing ...
KNX_COMMAND_INDIVIDUAL_ADDR_REQUEST
Repeated: 1
Priority: 0
Source: 1.1.1
Target Physical: 15.15.20
Routing Counter: 5
Payload Length: 1
Command: hex=5 bin=101
First Data Byte  hex=5	bin=101
Checksum matches
Processing ... *DONE*

Processing ...
KNX_COMMAND_INDIVIDUAL_ADDR_REQUEST
Repeated: 1
Priority: 0
Source: 1.1.1
Target Physical: 15.15.20
Routing Counter: 5
Payload Length: 1
Command: hex=5 bin=101
First Data Byte  hex=5	bin=101
Checksum matches
Processing ... *DONE*

Processing ...
--> KNX command answer
Repeated: 0
Priority: 0
Source: 1.1.1
Target Physical: 15.15.20
Routing Counter: 5
Payload Length: 1
Command: hex=1 bin=1
First Data Byte  hex=24	bin=100100
Checksum matches
Processing ... *DONE*

Processing ...
--> KNX command answer
Repeated: 1
Priority: 0
Source: 1.1.1
Target Physical: 15.15.20
Routing Counter: 5
Payload Length: 1
Command: hex=1 bin=1
First Data Byte  hex=4	bin=100
Checksum matches
Processing ... *DONE*

Processing ...
--> KNX command answer
Repeated: 1
Priority: 0
Source: 1.1.1
Target Physical: 15.15.20
Routing Counter: 5
Payload Length: 1
Command: hex=1 bin=1
First Data Byte  hex=4	bin=100
Checksum matches
Processing ... *DONE*

Processing ...
--> KNX command answer
Repeated: 1
Priority: 0
Source: 1.1.1
Target Physical: 15.15.20
Routing Counter: 5
Payload Length: 1
Command: hex=1 bin=1
First Data Byte  hex=4	bin=100
Checksum matches
Processing ... *DONE*

Processing ...
KNX_COMMAND_MEM_WRITE received
Repeated: 0
Priority: 3
Source: 1.1.1
Target Physical: 15.15.20
Routing Counter: 5
Payload Length: 16
Command: hex=A bin=1010
First Data Byte  hex=C	bin=1100
Data Byte 2      hex=0	bin=0
Data Byte 3      hex=0	bin=0
Data Byte 4      hex=20	bin=100000
Data Byte 5      hex=1	bin=1
Data Byte 6      hex=0	bin=0
Data Byte 7      hex=0	bin=0
Data Byte 8      hex=0	bin=0
Data Byte 9      hex=0	bin=0
Data Byte 10      hex=0	bin=0
Data Byte 11      hex=0	bin=0
Data Byte 12      hex=0	bin=0
Data Byte 13      hex=0	bin=0
Data Byte 14      hex=0	bin=0
Data Byte 15      hex=1	bin=1
Checksum matches
Processing ... *DONE*

Processing ...
KNX_COMMAND_MEM_WRITE received
Repeated: 1
Priority: 3
Source: 1.1.1
Target Physical: 15.15.20
Routing Counter: 5
Payload Length: 16
Command: hex=A bin=1010
First Data Byte  hex=C	bin=1100
Data Byte 2      hex=0	bin=0
Data Byte 3      hex=0	bin=0
Data Byte 4      hex=20	bin=100000
Data Byte 5      hex=1	bin=1
Data Byte 6      hex=0	bin=0
Data Byte 7      hex=0	bin=0
Data Byte 8      hex=0	bin=0
Data Byte 9      hex=0	bin=0
Data Byte 10      hex=0	bin=0
Data Byte 11      hex=0	bin=0
Data Byte 12      hex=0	bin=0
Data Byte 13      hex=0	bin=0
Data Byte 14      hex=0	bin=0
Data Byte 15      hex=1	bin=1
Checksum matches
Processing ... *DONE*

Processing ...
KNX_COMMAND_MEM_WRITE received
Repeated: 1
Priority: 3
Source: 1.1.1
Target Physical: 15.15.20
Routing Counter: 5
Payload Length: 16
Command: hex=A bin=1010
First Data Byte  hex=C	bin=1100
Data Byte 2      hex=0	bin=0
Data Byte 3      hex=0	bin=0
Data Byte 4      hex=20	bin=100000
Data Byte 5      hex=1	bin=1
Data Byte 6      hex=0	bin=0
Data Byte 7      hex=0	bin=0
Data Byte 8      hex=0	bin=0
Data Byte 9      hex=0	bin=0
Data Byte 10      hex=0	bin=0
Data Byte 11      hex=0	bin=0
Data Byte 12      hex=0	bin=0
Data Byte 13      hex=0	bin=0
Data Byte 14      hex=0	bin=0
Data Byte 15      hex=1	bin=1
Checksum matches
Processing ... *DONE*

Processing ...
KNX_COMMAND_MEM_WRITE received
Repeated: 1
Priority: 3
Source: 1.1.1
Target Physical: 15.15.20
Routing Counter: 5
Payload Length: 16
Command: hex=A bin=1010
First Data Byte  hex=C	bin=1100
Data Byte 2      hex=0	bin=0
Data Byte 3      hex=0	bin=0
Data Byte 4      hex=20	bin=100000
Data Byte 5      hex=1	bin=1
Data Byte 6      hex=0	bin=0
Data Byte 7      hex=0	bin=0
Data Byte 8      hex=0	bin=0
Data Byte 9      hex=0	bin=0
Data Byte 10      hex=0	bin=0
Data Byte 11      hex=0	bin=0
Data Byte 12      hex=0	bin=0
Data Byte 13      hex=0	bin=0
Data Byte 14      hex=0	bin=0
Data Byte 15      hex=1	bin=1
Checksum matches
Processing ... *DONE*

Processing ...
KNX_COMMAND_MEM_WRITE received
Repeated: 0
Priority: 3
Source: 1.1.1
Target Physical: 15.15.20
Routing Counter: 5
Payload Length: 16
Command: hex=A bin=1010
First Data Byte  hex=C	bin=1100
Data Byte 2      hex=0	bin=0
Data Byte 3      hex=0	bin=0
Data Byte 4      hex=20	bin=100000
Data Byte 5      hex=1	bin=1
Data Byte 6      hex=0	bin=0
Data Byte 7      hex=0	bin=0
Data Byte 8      hex=0	bin=0
Data Byte 9      hex=0	bin=0
Data Byte 10      hex=0	bin=0
Data Byte 11      hex=0	bin=0
Data Byte 12      hex=0	bin=0
Data Byte 13      hex=0	bin=0
Data Byte 14      hex=0	bin=0
Data Byte 15      hex=1	bin=1
Checksum matches
Processing ... *DONE*

Processing ...
KNX_COMMAND_MEM_WRITE received
Repeated: 1
Priority: 3
Source: 1.1.1
Target Physical: 15.15.20
Routing Counter: 5
Payload Length: 16
Command: hex=A bin=1010
First Data Byte  hex=C	bin=1100
Data Byte 2      hex=0	bin=0
Data Byte 3      hex=0	bin=0
Data Byte 4      hex=20	bin=100000
Data Byte 5      hex=1	bin=1
Data Byte 6      hex=0	bin=0
Data Byte 7      hex=0	bin=0
Data Byte 8      hex=0	bin=0
Data Byte 9      hex=0	bin=0
Data Byte 10      hex=0	bin=0
Data Byte 11      hex=0	bin=0
Data Byte 12      hex=0	bin=0
Data Byte 13      hex=0	bin=0
Data Byte 14      hex=0	bin=0
Data Byte 15      hex=1	bin=1
Checksum matches
Processing ... *DONE*

Processing ...
KNX_COMMAND_MEM_WRITE received
Repeated: 1
Priority: 3
Source: 1.1.1
Target Physical: 15.15.20
Routing Counter: 5
Payload Length: 16
Command: hex=A bin=1010
First Data Byte  hex=C	bin=1100
Data Byte 2      hex=0	bin=0
Data Byte 3      hex=0	bin=0
Data Byte 4      hex=20	bin=100000
Data Byte 5      hex=1	bin=1
Data Byte 6      hex=0	bin=0
Data Byte 7      hex=0	bin=0
Data Byte 8      hex=0	bin=0
Data Byte 9      hex=0	bin=0
Data Byte 10      hex=0	bin=0
Data Byte 11      hex=0	bin=0
Data Byte 12      hex=0	bin=0
Data Byte 13      hex=0	bin=0
Data Byte 14      hex=0	bin=0
Data Byte 15      hex=1	bin=1
Checksum matches
Processing ... *DONE*

Processing ...
KNX_COMMAND_MEM_WRITE received
Repeated: 0
Priority: 3
Source: 1.1.1
Target Physical: 15.15.20
Routing Counter: 5
Payload Length: 16
Command: hex=A bin=1010
First Data Byte  hex=C	bin=1100
Data Byte 2      hex=0	bin=0
Data Byte 3      hex=0	bin=0
Data Byte 4      hex=20	bin=100000
Data Byte 5      hex=1	bin=1
Data Byte 6      hex=0	bin=0
Data Byte 7      hex=0	bin=0
Data Byte 8      hex=0	bin=0
Data Byte 9      hex=0	bin=0
Data Byte 10      hex=0	bin=0
Data Byte 11      hex=0	bin=0
Data Byte 12      hex=0	bin=0
Data Byte 13      hex=0	bin=0
Data Byte 14      hex=0	bin=0
Data Byte 15      hex=1	bin=1
Checksum matches
Processing ... *DONE*

Processing ...
KNX_COMMAND_MEM_WRITE received
Repeated: 1
Priority: 3
Source: 1.1.1
Target Physical: 15.15.20
Routing Counter: 5
Payload Length: 16
Command: hex=A bin=1010
First Data Byte  hex=C	bin=1100
Data Byte 2      hex=0	bin=0
Data Byte 3      hex=0	bin=0
Data Byte 4      hex=20	bin=100000
Data Byte 5      hex=1	bin=1
Data Byte 6      hex=0	bin=0
Data Byte 7      hex=0	bin=0
Data Byte 8      hex=0	bin=0
Data Byte 9      hex=0	bin=0
Data Byte 10      hex=0	bin=0
Data Byte 11      hex=0	bin=0
Data Byte 12      hex=0	bin=0
Data Byte 13      hex=0	bin=0
Data Byte 14      hex=0	bin=0
Data Byte 15      hex=1	bin=1
Checksum matches
Processing ... *DONE*

Processing ...
KNX_COMMAND_MEM_WRITE received
Repeated: 1
Priority: 3
Source: 1.1.1
Target Physical: 15.15.20
Routing Counter: 5
Payload Length: 16
Command: hex=A bin=1010
First Data Byte  hex=C	bin=1100
Data Byte 2      hex=0	bin=0
Data Byte 3      hex=0	bin=0
Data Byte 4      hex=20	bin=100000
Data Byte 5      hex=1	bin=1
Data Byte 6      hex=0	bin=0
Data Byte 7      hex=0	bin=0
Data Byte 8      hex=0	bin=0
Data Byte 9      hex=0	bin=0
Data Byte 10      hex=0	bin=0
Data Byte 11      hex=0	bin=0
Data Byte 12      hex=0	bin=0
Data Byte 13      hex=0	bin=0
Data Byte 14      hex=0	bin=0
Data Byte 15      hex=1	bin=1
Checksum matches
Processing ... *DONE*

Processing ...
KNX_COMMAND_MEM_WRITE received
Repeated: 0
Priority: 3
Source: 1.1.1
Target Physical: 15.15.20
Routing Counter: 5
Payload Length: 16
Command: hex=A bin=1010
First Data Byte  hex=C	bin=1100
Data Byte 2      hex=0	bin=0
Data Byte 3      hex=0	bin=0
Data Byte 4      hex=20	bin=100000
Data Byte 5      hex=1	bin=1
Data Byte 6      hex=0	bin=0
Data Byte 7      hex=0	bin=0
Data Byte 8      hex=0	bin=0
Data Byte 9      hex=0	bin=0
Data Byte 10      hex=0	bin=0
Data Byte 11      hex=0	bin=0
Data Byte 12      hex=0	bin=0
Data Byte 13      hex=0	bin=0
Data Byte 14      hex=0	bin=0
Data Byte 15      hex=1	bin=1
Checksum matches
Processing ... *DONE*

Processing ...
KNX_COMMAND_MEM_WRITE received
Repeated: 1
Priority: 3
Source: 1.1.1
Target Physical: 15.15.20
Routing Counter: 5
Payload Length: 16
Command: hex=A bin=1010
First Data Byte  hex=C	bin=1100
Data Byte 2      hex=0	bin=0
Data Byte 3      hex=0	bin=0
Data Byte 4      hex=20	bin=100000
Data Byte 5      hex=1	bin=1
Data Byte 6      hex=0	bin=0
Data Byte 7      hex=0	bin=0
Data Byte 8      hex=0	bin=0
Data Byte 9      hex=0	bin=0
Data Byte 10      hex=0	bin=0
Data Byte 11      hex=0	bin=0
Data Byte 12      hex=0	bin=0
Data Byte 13      hex=0	bin=0
Data Byte 14      hex=0	bin=0
Data Byte 15      hex=1	bin=1
Checksum matches
Processing ... *DONE*

Processing ...
KNX_COMMAND_MEM_WRITE received
Repeated: 1
Priority: 3
Source: 1.1.1
Target Physical: 15.15.20
Routing Counter: 5
Payload Length: 16
Command: hex=A bin=1010
First Data Byte  hex=C	bin=1100
Data Byte 2      hex=0	bin=0
Data Byte 3      hex=0	bin=0
Data Byte 4      hex=20	bin=100000
Data Byte 5      hex=1	bin=1
Data Byte 6      hex=0	bin=0
Data Byte 7      hex=0	bin=0
Data Byte 8      hex=0	bin=0
Data Byte 9      hex=0	bin=0
Data Byte 10      hex=0	bin=0
Data Byte 11      hex=0	bin=0
Data Byte 12      hex=0	bin=0
Data Byte 13      hex=0	bin=0
Data Byte 14      hex=0	bin=0
Data Byte 15      hex=1	bin=1
Checksum matches
Processing ... *DONE*

Processing ...
KNX_COMMAND_MEM_WRITE received
Repeated: 1
Priority: 3
Source: 1.1.1
Target Physical: 15.15.20
Routing Counter: 5
Payload Length: 16
Command: hex=A bin=1010
First Data Byte  hex=C	bin=1100
Data Byte 2      hex=0	bin=0
Data Byte 3      hex=0	bin=0
Data Byte 4      hex=20	bin=100000
Data Byte 5      hex=1	bin=1
Data Byte 6      hex=0	bin=0
Data Byte 7      hex=0	bin=0
Data Byte 8      hex=0	bin=0
Data Byte 9      hex=0	bin=0
Data Byte 10      hex=0	bin=0
Data Byte 11      hex=0	bin=0
Data Byte 12      hex=0	bin=0
Data Byte 13      hex=0	bin=0
Data Byte 14      hex=0	bin=0
Data Byte 15      hex=1	bin=1
Checksum matches
Processing ... *DONE*

Processing ...
KNX_COMMAND_INDIVIDUAL_ADDR_REQUEST
Repeated: 0
Priority: 0
Source: 1.1.1
Target Physical: 15.15.20
Routing Counter: 5
Payload Length: 1
Command: hex=5 bin=101
First Data Byte  hex=25	bin=100101
Checksum matches
Processing ... *DONE*

Processing ...
KNX_COMMAND_INDIVIDUAL_ADDR_REQUEST
Repeated: 1
Priority: 0
Source: 1.1.1
Target Physical: 15.15.20
Routing Counter: 5
Payload Length: 1
Command: hex=5 bin=101
First Data Byte  hex=5	bin=101
Checksum matches
Processing ... *DONE*

Processing ...
KNX_COMMAND_INDIVIDUAL_ADDR_REQUEST
Repeated: 1
Priority: 0
Source: 1.1.1
Target Physical: 15.15.20
Routing Counter: 5
Payload Length: 1
Command: hex=5 bin=101
First Data Byte  hex=5	bin=101
Checksum matches
Processing ... *DONE*

Processing ...
KNX_COMMAND_INDIVIDUAL_ADDR_REQUEST
Repeated: 1
Priority: 0
Source: 1.1.1
Target Physical: 15.15.20
Routing Counter: 5
Payload Length: 1
Command: hex=5 bin=101
First Data Byte  hex=5	bin=101
Checksum matches
Processing ... *DONE*
```

Auffällig sind die 4 Stück "KNX command answer" ... Dachte bisher die werden nur als Antwort auf ein request/Read gesendet?
Auf Calimero-Seite werden beim "Connect" die ersten zwei davon ausgelöst.

Danach wie die APDU-Länge versucht zu lesen (wird über propread gemacht).
Schlägt das fehl (wird nicht beantwortet), wird ein Default angenommen.

Danach wird die PA des Gerätes angefragt. Wieso und warum und vor allem von welcher Codestelle aus: Noch unklar.

Dann kommen weitere 4 Stück "answer" Befehle (wieso schon wieder?) und dann endlich der MemWrite.

Da noch keiner der Anfragen "beantwortet" wird, nehme ich an, dass einfach mehrfach angefragt wird (vorsorge gegen Paketverlust?).

Abgeschlossen wird das dann nochmal mit der Anfrage nach der PA.


Muss nun Stück für Stück die Anfragen beantworten und schauen wie sich das ganze verhält.

