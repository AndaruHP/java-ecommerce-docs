# Mermaid test page

This page is hidden from the navigation. It exists so we can confirm that Zensical renders the two diagram types this site uses.

The text below is only a caption. On a real page, the prose explains the idea first, and the diagram comes second.

## Sequence diagram

A sequence diagram shows messages in time order. Alice sends a checkout request to the gateway. The gateway forwards it to order-service. Order-service replies, and the gateway returns that reply to Alice.

```mermaid
sequenceDiagram
  autonumber
  Alice->>Gateway: POST /api/1.0/orders
  Gateway->>OrderService: forward checkout request
  OrderService-->>Gateway: order created
  Gateway-->>Alice: 201 Created
```

## Flowchart

A flowchart shows structure or branching. After payment, checkout has three possible outcomes: paid, failed, or still waiting.

```mermaid
flowchart TD
  Pay[Charge payment] --> Outcome{What came back?}
  Outcome -->|success| Paid[Order is PAID]
  Outcome -->|failure| Failed[Order is FAILED]
  Outcome -->|delay| Pending[Order stays pending]
```
