# Reflection

## 1. Key differences between unary, server streaming, and bi-directional streaming?

Unary sends one request and gets one response, best for simple operations like payment processing. Server streaming sends one request but receives multiple responses, ideal for large data like transaction history. Bi-directional streaming allows both sides to send and receive simultaneously, best for real-time interactions like chat applications.

## 2. Security considerations in gRPC Rust implementation?

Key considerations include implementing token-based authentication (JWT/OAuth2) via interceptors, adding authorization checks per RPC method, and enabling TLS encryption for data in transit. Our tutorial used plaintext HTTP which is insecure and should never be used in production.

## 3. Challenges in bidirectional streaming for chat applications?

Main challenges include handling unexpected disconnections gracefully, managing backpressure when messages are produced faster than consumed, and safely handling concurrency between simultaneous read and write tasks using Rust's async primitives like mpsc channels.

## 4. Advantages and disadvantages of ReceiverStream?

ReceiverStream easily bridges Tokio's mpsc channel with tonic's Stream trait and handles backpressure naturally. However it adds complexity by requiring separate sender/receiver management and lacks built-in handling for when the receiver is dropped prematurely.

## 5. How to structure gRPC code for modularity?

Each service should be in its own module (e.g. `src/services/payment.rs`). Shared logic like authentication and error handling should be extracted into utility modules. Mock implementations of service traits can be used to simplify testing.

## 6. Additional steps for complex payment processing?

A real implementation would need input validation, database integration, connection to a payment gateway, proper error status codes (invalid_argument, internal), and idempotency keys to prevent duplicate payments on client retries.

## 7. Impact of gRPC on distributed system architecture?

gRPC encourages contract-first design via `.proto` files, enabling cross-language collaboration through code generation. However its limited browser support means systems needing web access must use gRPC-Web with a proxy or maintain a separate REST layer alongside gRPC.

## 8. HTTP/2 vs HTTP/1.1 and WebSocket?

HTTP/2 provides multiplexing, header compression, and lower latency compared to HTTP/1.1. However it is harder to debug since it uses binary framing unlike HTTP/1.1's readable text format. While WebSocket enables bidirectional communication, it lacks gRPC's structured service definitions and code generation.

## 9. REST request-response vs gRPC bidirectional streaming?

REST requires the client to initiate every interaction, making real-time features hard to implement efficiently and often requiring polling. gRPC bidirectional streaming allows both sides to send messages freely over a persistent connection, reducing latency and making it far better suited for real-time applications.

## 10. Schema-based Protobuf vs schema-less JSON?

Protobuf enforces strict contracts, catches errors at compile time, and produces smaller binary payloads. JSON is human-readable, more flexible, and easier to adopt for public APIs. The choice depends on whether you prioritize performance and reliability (Protobuf) or flexibility and readability (JSON).