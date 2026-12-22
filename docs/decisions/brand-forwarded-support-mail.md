---
status: "accepted"
date: 2026-12-22
decision-makers: "project owner"
consulted: "project owner"
informed: "project owner"
---

# Brand the forwarded copy of support mail

## Context and Problem Statement

Exosystems receives mail addressed to `support@exosystems.net` on its Tencent instance and keeps every message in the support mailbox. The owner also wants a copy at `exosystemsnet@gmail.com`. A server-level copy delivered to that address showed `support@exosystems.net` as the sender, so the recipient could not see who wrote the original message, and replying reached the support mailbox. The copy carried no ExoSystems identity and presented the original content without a designed layout.

The business need is a copy that identifies the original sender, preserves the content, carries ExoSystems branding, and sends replies back to the sender. The forwarded copy is a service that the owner reads outside the Exosystems mail system, so it must explain its own provenance.

## Decision Drivers

* The recipient sees the original sender's name and address.
* Replies to the forwarded copy reach the original sender.
* The original message stays in the support mailbox on the instance.
* The forwarded copy reproduces the original content with its formatting and links.
* The forwarded copy carries ExoSystems branding derived from the company sites.
* Outbound delivery uses an authorized submission service, because the cloud hosts block outbound port 25.

## Considered Options

* Transparent Postfix alias copy through the Brevo SMTP relay.
* Dovecot Sieve redirect managed through Roundcube.
* A program that composes a new branded message and submits it through the Brevo API.

## Decision Outcome

Chosen option: "A program that composes a new branded message and submits it through the Brevo API", because it shows the original sender, sets the reply path to that sender, reproduces the original content in a branded layout, and uses the authenticated Brevo API already reachable from the instance.

### Consequences

* Good, because the recipient sees the original sender and can reply to that person.
* Good, because the original stays in the support mailbox and the copy carries the ExoSystems identity.
* Good, because the layout lives in a file on the instance and can be restyled without changing the program.
* Bad, because the arrangement adds a program, a service account, and a layout file to maintain.
* Bad, because the copy depends on the Brevo API and on the registered sender address.

### Confirmation

A message sent to `support@exosystems.net` from an outside address is delivered to `exosystemsnet@gmail.com` with the original sender in the details block and the reply path set to that sender. The forwarder log records the reply address for each accepted submission, and the Postfix mail log records the handoff to the forward service. A test on 2026-12-22 produced both records with an empty mail queue.

## Pros and Cons of the Options

### Transparent Postfix alias copy through the Brevo SMTP relay

The alias file sends a copy of each message to a second address, and Postfix submits that copy through the relay configured in its main configuration.

* Good, because it uses the existing alias and relay configuration.
* Bad, because the sender shown to the recipient is the support address.
* Bad, because replies reach the support mailbox.
* Bad, because the copy has no branded layout.

### Dovecot Sieve redirect managed through Roundcube

A delivery-time filter in the mailbox redirects the message to a second address.

* Good, because the rule can be edited in the webmail interface.
* Good, because it works at delivery time without polling the mailbox.
* Bad, because a redirect preserves the message body and adds no branded layout.
* Bad, because neither the Sieve interpreter nor the managesieve service is installed on the instance.

### A program that composes a new branded message and submits it through the Brevo API

A Python program receives the message from Postfix through a pipe transport, fills a layout file with the original sender, date, subject, and content, sets the reply path to the original sender, and submits the result to Brevo.

* Good, because the recipient sees the original sender and can reply to that person.
* Good, because the original content keeps its formatting and links inside the branded layout.
* Good, because the API key is read from a file owned by the service account and is never printed.
* Neutral, because the layout uses the light ExoSystems surface with the anthracite color of the rotating product cards in the banner.
* Bad, because the program and its service account need maintenance.
* Bad, because delivery depends on the Brevo API remaining available.

## More Information

* [Exosystems email services](./exosystems-email-services.md)
* [Petition email templates](./petition-email-templates.md)
