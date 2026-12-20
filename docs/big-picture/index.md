# Big picture

This section shows the whole system: which program owns which job, how one purchase moves through those programs, and which work waits for an HTTP response.

Read these in order:

1. [The map](the-map.md): the gateway and 13 services, what each one owns, and where each one keeps data.
2. [One story, end to end](one-story.md): a product listing and one purchase, told as the main technical path.
3. [Synchronous vs asynchronous](sync-vs-async.md): HTTP calls that wait, and Kafka messages that arrive later.

The slower checkout path is [What happens when Alice clicks Checkout](../journeys/alice-clicks-checkout.md).
