The ICCR is a java based microservice. It provides Restful APIs that allows for management and control of an IOTA (IRI) process on a single machine. It functions as microservice by using the Wildfly Swarm framework. It requires  java version 1.8 or greater to be installed on the target machine.

- The ICCR is a single JAR file distributed in an TAR gzipped archive.

- The ICCR is distributed with control scripts to that manage its life-cycle (start, stop, status).

- The ICCR is a lightweight standalone executable that does not require any other framework to execute.

- The ICCR exposes  Restful APIs using standard HTTP operations based as the basis for control of an IOTA instance.

- The ICCR supports HTTPS using self-signed PKI certificates.

- The ICCR supports authorized client usage only by means of an API access key.