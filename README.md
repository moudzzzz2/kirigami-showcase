# Kirigami

**Software that answers a business's customers on their messaging apps and prepares their orders.** It is made for Lebanese shops, wholesalers and distributors.

**Status:** in development. It runs locally and is not deployed to production. The code is private.

> Every screenshot below comes from the local demo: made-up companies and customers, seeded data and simulated channels. No real messages are sent, and the figures are not business results.

## The problem

Customers order over chat, at any hour and in mixed languages. Someone has to read each message, check prices, write down the order and confirm it. Kirigami is designed to do that first part and hand the order to staff.

The app has two sides: a **company workspace** for each business, and a **platform console** for whoever runs Kirigami.

# AI and automation

## From message to order

```mermaid
flowchart LR
    A[Customer message] --> B[Saved and queued]
    B --> C[AI reads it with company facts, catalog and customer history]
    C --> D[Server checks each action and works out prices]
    D --> E[Reply sent]
    E --> F[Team sees it in the inbox]
```

## What the AI is designed to do

- **Understand the customer:** Arabic, Arabizi, English and French, including voice notes through transcription.
- **Answer questions** about products, delivery, payment, hours and policies from the company's published information, and offer to ask the team when it isn't sure.
- **Take an order:** settle product, quantity, delivery or pickup and address, send a summary, and place it only after the customer says yes.
- **Remember the customer:** saved addresses, usual items and open orders.
- **Stay on topic:** it politely declines requests unrelated to the business.

## What the AI cannot do

The model suggests actions; the server decides whether to allow them.

- It cannot set or change a price. Prices and delivery fees are calculated by the server.
- It cannot see another company's data or other customers' prices.
- It cannot manage users or accept payments.
- Practice chats cannot message real customers or create real orders.

## What is automated

| Task | How it works |
|---|---|
| Incoming messages | Saved first, then processed in the background, so a restart does not lose them |
| Replies | Queued for sending; an uncertain send is not blindly repeated |
| Orders | Details and prices are checked again before an order is placed |
| Human takeover | When a person replies, the assistant pauses until someone resumes it |
| Alerts | Chats and orders that need a person are flagged for review |
| Catalog import | Reads a file or website and proposes products for a person to approve |

## Models and testing

An administrator chooses the model, through Gemini or OpenRouter, and voice notes use ElevenLabs.

**Not yet tested with real AI models or live messaging accounts.** The local demo uses a scripted stand-in, so the conversations in these screenshots are not AI output.

# Company workspace

## Overview

![Company overview with order value, orders, conversations and customers](screenshots/overview.jpg)

What a business owner sees first: order value, orders, conversations handled, customers, plan usage and whether each channel is connected.

## Inbox

![One inbox for all channels with a customer conversation and order history](screenshots/inbox.jpg)

WhatsApp, Instagram, Messenger, Telegram and SMS in one list. Beside each chat are the customer's usual items and past orders. Chats that need a person are marked for review.

## Orders

![Order list with status, channel, payment and total](screenshots/orders.jpg)

Each order moves from draft to awaiting the customer, confirmed, preparing, out for delivery and completed. The customer's own yes places the order on the team's list, after the server has checked the details and prices.

## Catalog

![Product catalog with SKU, category, price and availability](screenshots/products.jpg)

Products with their prices and availability. Prices are calculated on the server from this catalog.

# Platform console

Where the operator manages every company on the platform. In the demo this is Alex Morgan, a made-up platform owner.

## Platform overview

![Platform console with company count, agreements, company health and service health](screenshots/console-overview.jpg)

Companies, trials, agreements and payments at a glance, a health score for each company with the weakest first, and the state of processing jobs and channels.

## Companies

![List of companies with status, plan, channels and people](screenshots/console-companies.jpg)

Each business with its plan, connected channels and number of people. New companies are added from here.

## Users and access

![List of people with their company, role and access](screenshots/console-users.jpg)

Who can sign in, for which company, and with what role: owner, agent or viewer.

## Audit trail

![Audit trail of sign-ins, changes and actions](screenshots/console-audit.jpg)

A record of sign-ins, changes and administrative actions, newest first.

## Also designed to include

- Service requests such as balance checks
- Broadcasts and team access
- Separate data for each company

## Built with

Next.js, React and TypeScript · Python and FastAPI · PostgreSQL · Celery and Redis · Keycloak · Docker Compose
