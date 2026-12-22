---
status: "accepted"
date: 2026-12-22
decision-makers: "thalperi@gmail.com"
---

# Brand the forwarded copy of support mail

## Context and Problem Statement

Mail addressed to `support@exosystems.net` arrives at the mail server and stays in the support mailbox. The owner needs a copy at an external mailbox (Gmail). A server-level copy showed the support address as the sender, so the recipient could not see who wrote the message or reply to that person, and the copy carried no ExoSystems identity. The copy must identify the original sender, preserve the content, carry the ExoSystems layout, and direct replies to the sender.

## Decision Drivers

* The recipient sees the original sender's name and address.
* Replies reach the original sender.
* The original stays in the support mailbox.
* The copy reproduces the original content inside the ExoSystems layout.
* Delivery uses the outbound mail relay (Brevo) on an allowed submission port.

## Considered Options

* Server-level copy through the relay.
* Delivery-time filter in the mailbox, edited in the webmail interface.
* Program that composes a new message and submits it through the relay's sending interface.

## Decision Outcome

Chosen option: "Program that composes a new message and submits it through the relay's sending interface", because it shows the original sender, directs replies to that sender, reproduces the content in the branded layout, and uses the existing authenticated submission path.

### Consequences

* Good, because the recipient sees the sender and can reply to that person.
* Good, because the original stays in the support mailbox.
* Bad, because the program and its service account need upkeep.

## Pros and Cons of the Options

### Server-level copy through the relay

* Good, because it uses existing alias and relay settings.
* Bad, because the sender shown is the support address.
* Bad, because replies reach the support mailbox.
* Bad, because the copy has no branded layout.

### Delivery-time filter in the mailbox

* Good, because the rule is edited in the webmail interface.
* Good, because it runs at delivery time.
* Bad, because it cannot carry the branded layout.

### Program that composes a new message

* Good, because the recipient sees the original sender and replies reach that person.
* Good, because the original content keeps its formatting and links in the branded layout.
* Bad, because the program and its service account need maintenance.
