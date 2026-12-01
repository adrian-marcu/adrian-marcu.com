---
title: Payment Webhooks Arrive Out of Order. Design for It.
description: Webhooks get retried, duplicated and shuffled. Here is how to make
  Stripe webhook handlers in Spring Boot idempotent and safe against
  out-of-order events.
pubDate: 2026-12-01T23:18:23.677Z
linkedin: >-
  When I added Stripe payments to my SaaS, the webhook endpoint in Spring Boot
  looked done.

  Then the debugging started: Stripe events don't always arrive in the order
  they happened.


  Payment webhooks get retried, duplicated, delayed and shuffled. A handler that
  assumes one event, one call, in order will sooner or later roll a customer
  back to an old plan or bill them twice.


  What works:


  → Verify the Stripe signature against the raw request body, before any JSON
  parsing.

  → Deduplicate by event ID with a unique index in the database, not a "check,
  then insert" in code.

  → Treat each webhook as a signal that something changed. Re-fetch the current
  state from the API, return 200 fast and do the work asynchronously.


  Before my own product I worked on payments systems for a card network, an
  instant payments clearing house and a multi-channel payments provider. The
  same rule applied there: assume messages can be duplicated, delayed or
  reordered, and design so the result is still correct.


  The full post has the Spring Boot code and a way to reconcile the events you
  will eventually miss.


  If your team is wiring up payment webhooks right now, happy to compare notes.
  Send me a message.
---
When I wired up Stripe for my SaaS, I created a test account, a few fake products and a webhook endpoint. It looked done. Then the debugging started, because **Stripe events don't always arrive in the order they happened**. I wrote about that in [part 2 of my SaaS journey](/my-journey-into-building-a-saas-product-part-2/) as a one-liner, but it deserves a full post, because it's a very easy thing to learn the hard way.

So here is what I'd tell anyone building a webhook handler for payments, whether it's Stripe or another provider.

## The happy path is a lie

The mental model most of us start with is simple: something happens at the provider, they call your endpoint, you update your database. One event, one call, in order.

Reality looks different:

- **Events can be delivered more than once.** If your endpoint times out or returns an error, the provider retries. Sometimes it retries even when you did process the event, because your `200` never made it back.
- **Events can arrive out of order.** Stripe says this explicitly in its docs: it doesn't guarantee delivery order. You can get `customer.subscription.updated` before `customer.subscription.created`, or an old update after a newer one.
- **Events can arrive late.** Retries back off over a long period, so an event can show up hours after the thing it describes.
- **Anyone can call your endpoint.** It's a public URL. Without verification, it's an open door into your billing logic.

Sounds manageable right? It is, as long as you design for it from day one instead of patching it after a customer gets downgraded by a stale event.

## Rule 1: verify the signature, using the raw body

Stripe signs every webhook with a secret that belongs to your endpoint and sends the signature in the `Stripe-Signature` header. The official Java library checks it for you. The catch is that the check is done against the **exact raw payload**, so you must not let a JSON mapper parse and re-serialize the body first.

In Spring Boot, take the body as a `String`:

```java
@PostMapping("/webhooks/stripe")
public ResponseEntity<Void> handle(@RequestBody String payload,
                                   @RequestHeader("Stripe-Signature") String signature) {
    Event event;
    try {
        event = Webhook.constructEvent(payload, signature, endpointSecret);
    } catch (SignatureVerificationException e) {
        return ResponseEntity.badRequest().build();
    }
    webhookService.accept(event);
    return ResponseEntity.ok().build();
}
```

Keep the endpoint secret in a secret manager, not in `application.yml`. Also remember to exclude this path from CSRF protection in Spring Security if you have it enabled; the signature is your authentication here.

## Rule 2: make processing idempotent

Every Stripe event has a unique ID (`evt_...`). That ID is your idempotency key. Before doing any work, record that you've seen it, and make the database enforce uniqueness, not your application code:

```java
public void accept(Event event) {
    boolean firstTime = processedEvents.insertIfAbsent(event.getId());
    if (!firstTime) {
        return; // already handled, a retry or a duplicate
    }
    dispatch(event);
}
```

`insertIfAbsent` should rely on a unique index (a primary key in SQL, a unique index in MongoDB) and treat a duplicate-key error as "already seen". A "check, then insert" in two steps has a race: two deliveries of the same event can both pass the check when they hit two instances at the same time.

One trade-off to be honest about: if you record the event and then crash before finishing the work, you've marked it as processed when it wasn't. Two ways out:

- Record the event and do the work **in the same transaction**, so they succeed or fail together.
- Or store the event with a status (`RECEIVED`, `DONE`) and have a job that picks up anything stuck in `RECEIVED`.

Which one fits depends on your database and how heavy the work is. Either is better than nothing.

## Rule 3: don't trust the order, trust the current state

This is the one that bit me. The tempting approach is to apply each event as a change: "subscription updated to plan X, so set plan X". If an older update arrives after a newer one, you've just rolled your customer back to an old plan.

Comparing timestamps helps a bit, but the `created` field on an event has one-second resolution, so two quick changes can share the same value. It's not a reliable tiebreaker.

What works better is to treat the webhook as a **notification that something changed**, not as the source of truth. When the event arrives, fetch the current object from the API and sync your local copy from it:

```java
private void onSubscriptionChanged(Event event) throws StripeException {
    String subscriptionId = ((Subscription) event.getDataObjectDeserializer()
            .getObject().orElseThrow()).getId();
    Subscription current = Subscription.retrieve(subscriptionId);
    subscriptions.syncFrom(current);
}
```

Now the order doesn't matter. Whichever event arrives last, you end up with the latest state, because you asked the provider for it. A stale event just triggers a harmless re-sync.

The cost is one extra API call per event, and you need to keep an eye on rate limits if you process a lot of them. For most products that's a very good trade.

## Rule 4: acknowledge fast, work later

Providers expect a quick `2xx`. If your handler sends emails, calls other services and recalculates invoices before it answers, it will eventually time out, the provider will retry, and you're back to duplicates.

Keep the endpoint thin: verify, store, return `200`. Then process asynchronously from your own table or a queue. On Google Cloud that could be Cloud Tasks or Pub/Sub; on AWS, SQS. Your own retry logic is now under your control instead of the provider's.

## Rule 5: plan for missed events

Even with all of this, assume that one day you'll miss events: a bad deploy, an expired secret, an endpoint that was down longer than the retry window. Two things make that survivable:

- **Monitor failed deliveries.** The Stripe dashboard shows them, and you should alert on webhook errors in your own logs too.
- **Have a reconciliation path.** Because you already sync from the current state (rule 3), a scheduled job that runs the same sync function fixes drift without any special code. It can walk recent events through the Events API (Stripe keeps them for 30 days) or simply go through your active subscriptions.

## Why this matters beyond Stripe

Before building my own product, I worked on payments systems for a card network (real-time payments), an instant payments clearing house and a multi-channel payments provider, including ISO 20022 validations for credit transfer messages between banks. Different scale, but the same principle applies to any system that moves money between parties: **assume messages can be duplicated, delayed or reordered**, and design so the result is still correct.

Webhooks are just the same problem in a smaller package. A short checklist:

1. Verify the signature against the raw body.
2. Deduplicate by event ID, enforced by a unique index.
3. Re-fetch the current state instead of trusting event order.
4. Return `2xx` fast and process asynchronously.
5. Monitor failures and reconcile on a schedule.

None of this is hard to build. It's just much cheaper to build it before the first customer gets billed twice than after.
