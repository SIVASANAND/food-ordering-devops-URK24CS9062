# API Gateway and microservices best practices

## API Gateway
An API Gateway provides a single entry point for clients and routes requests to the appropriate service. It can support authentication and rate limiting to control access and request volume.

For example, when a customer selects Place Order, the client sends a request to the gateway, which routes it to the Order Service. The service processes the order and returns a response through the gateway.

## Five microservices best practices
1. **Single responsibility:** Each service handles one business responsibility, such as payments or orders.
2. **Loose coupling:** Services communicate through defined interfaces rather than depending on internal implementations.
3. **Independent deployment:** Update and release a service without redeploying the entire platform, provided interfaces remain compatible.
4. **Fault isolation:** Use timeouts and controlled error handling to reduce the spread of service failures.
5. **Independent scaling:** Increase resources for busy services, such as Order Service during peak meal times, without scaling every service.

This is a conceptual design; gateway coding is not required in Module 1.
