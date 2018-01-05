 The ICCR is installed in /opt/iccr.
- it is controlled by the execution of the script `/opt/iccr/bin/iccr-ctl`.
- it executes library code contained in the JAR file `/opt/iccr/lib/iccr.jar`.
- it is configured by properties defined in `/opt/iccr/conf/iccr.properties`.
- it writes server output to a log file contained in `/opt/iccr/logs`.
- it writes event data in CSV format to an audit file contained in `/opt/iccr/data`.
- it copies downloaded IOTA IRI files into `/opt/iccr/download`.
- it maintains backup copies of previous IOTA IRI file version in `/opt/iccr/bak`.