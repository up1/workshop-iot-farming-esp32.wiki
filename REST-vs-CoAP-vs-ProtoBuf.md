# REST vs CoAP vs [ProtoBuf](https://protobuf.dev/)

## REST vs CoAP
* REST(Representational State Transfer) over HTTP
* CoAP(Constrained Application Protocol)



### Comparision
Feature | REST (HTTP/HTTPS) | CoAP (RFC 7252)
-- | -- | --
Core Purpose | Standard web services, cloud APIs, and general-purpose networking | Constrained IoT devices, M2M communication, and low-power networks
Transport Protocol | TCP (connection-oriented; HTTP/3 uses QUIC/UDP) | UDP (connectionless, lower overhead)
Header Format | Text-based (hundreds of bytes) | Compact binary (4-byte fixed header)
Common Payloads | JSON, XML, HTML, plain text | CBOR (binary JSON), plain text, compact binary
Methods | GET, POST, PUT, DELETE, PATCH, etc. | GET, POST, PUT, DELETE
Reliability | Built into TCP (automatic retries and ordering) | Optional at the application layer (Confirmable vs. Non-confirmable messages)
Push / Subscriptions | Requires polling, WebSockets, or Server-Sent Events | Built-in Observe extension (GET with Observe option)
Multicast Support | No (unicast over TCP) | Yes (native IP multicast over UDP, ideal for group commands like turning off lights)
Resource Discovery | External standards (OpenAPI/Swagger, HATEOAS) | Built-in via /.well-known/core
Security | TLS (HTTPS) | DTLS (Datagram TLS) or OSCORE
Power & Memory Footprint | High (requires full TCP/IP and TLS stacks) | Very low (runs on microcontrollers with tens of KB of RAM)
Browser & Web Support | Native everywhere | Not natively supported by browsers (requires a CoAP-to-HTTP proxy)

## Code Example
* https://github.com/up1/workshop-iot-farming-esp32/tree/main/workshop/esp32-rest-coap

