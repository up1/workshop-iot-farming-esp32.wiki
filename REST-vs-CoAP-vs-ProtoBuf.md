# REST vs CoAP vs [ProtoBuf](https://protobuf.dev/)

## REST vs CoAP
* REST(Representational State Transfer) over HTTP
* CoAP(Constrained Application Protocol)



### Comparision

| Metric | CoAP (Constrained Application Protocol) | HTTP REST API | MQTT (Message Queuing Telemetry Transport) | Protobuf (Protocol Buffers — Data Format) |
| :--- | :--- | :--- | :--- | :--- |
| **Role / Layer** | Application Protocol (Request/Response) | Application Protocol (Request/Response) | Application Protocol (Pub/Sub Broker) | Binary Serialization Format (Payload layer) |
| **Transport Layer** | UDP (connectionless, lightweight) | TCP (requires 3-way handshake + teardown) | TCP (persistent keep-alive connection) | Transport-agnostic (used over MQTT, HTTP, UDP) |
| **Header / Format Overhead** | **4 bytes** (binary format) | **200–800+ bytes** (ASCII text headers) | **2 bytes** (fixed binary header + topic string) | **1–2 bytes per field** (binary tags, no text keys) |
| **Typical Packet Size** | ~50–100 bytes total | ~300–1,000+ bytes total | ~20–80 bytes total (after initial CONNECT) | **30–70% smaller** than equivalent JSON payloads |
| **Mean Latency (ESP32)** | ~47–74 ms | ~449–1,419 ms | ~10–50 ms (when socket stays open) | Negligible parsing (<1 ms on ESP32 via Nanopb) |
| **Encryption** | DTLS (CoAPs) | TLS / HTTPS (heavy RAM/CPU spike on ESP32) | TLS / MQTTS (persistent TLS avoids repeated handshakes) | Relies on underlying transport (TLS / DTLS) |
| **Power Consumption** | **Lowest** for sporadic wake-and-sleep sensors | **Highest** (long active Wi-Fi & TCP overhead) | Low when persistent; higher if reconnecting per sleep | **Saves power** by shrinking air-time & CPU parsing |
| **Throughput (Large Data)** | Lower (best for small sensor payloads) | Higher (TCP handles large streams better) | Moderate (great for high-frequency small streams) | **Highest** serialization speed & compact bulk arrays |


## Code Example
* https://github.com/up1/workshop-iot-farming-esp32/tree/main/workshop/esp32-rest-coap

