### TCP connection - 
* TCP divides a stream of data into chunks, and then adds a TCP header to each chunk to create a TCP segment.
* A TCP segment consists of a header and a data section. 
* The TCP header contains 10 mandatory fields, and an optional extension field. 
* The payload data follows the header and contains the data for the application. 
* All TCP connections begin with a connection algorithm called the three-way handshake
* During this handshake, both the client and the server must agree on a starting packet sequence number that is used to guarantee ordering of future packets. 
### how does HTTPS or SSL work?

HTTPS is a secure form of the HTTP protocol. It wraps an encrypted layer around HTTP, Transport Layer Security (TLS). Clients and servers communicate using HTTP it is now secure because of the TLS wrapper.

The process involves a series of messages that go back and forth between the client and server. The process starts with initiating a connection. After that a process known as TCP slow start kicks in. At this point data is passed between the two parties via data packets and often requires multiple round trips.

https://blog.logrocket.com/how-browser-rendering-works-behind-the-scenes-6782b0e8fb10/

network protocol describes a style of communication over a network.