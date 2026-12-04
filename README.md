# Kirigami

**Software that answers a business's customers on their messaging apps and prepares their orders.** It is made for Lebanese shops, wholesalers and distributors.

**Status:** in development. It runs locally and is not deployed to production. The code is private.

> Every screenshot below comes from the local demo: made-up companies and customers, seeded data and simulated channels. No real messages are sent, and the figures are not business results.

## The problem

Customers order over chat, at any hour and in mixed languages. Someone has to read each message, check prices, write down the order and confirm it. Kirigami is designed to do that first part and hand the order to staff.

The app has two sides: a **company workspace** for each business, and a **platform console** for whoever runs Kirigami.

# Company workspace

## Overview

![Company overview with order value, orders, conversations and customers](screenshots/overview.jpg)

What a business owner sees first: order value, orders, conversations handled, customers, plan usage and whether each channel is connected.

## Inbox

![One inbox for all channels with a customer conversation and order history](screenshots/inbox.jpg)

WhatsApp, Instagram, Messenger, Telegram and SMS in one list. Beside each chat are the customer's usual items and past orders. Chats that need a person are marked for review.

## Orders

![Order list with status, channel, payment and total](screenshots/orders.jpg)

Each order moves from draft to awaiting the customer, confirmed, preparing, out for delivery and completed. The customer's confirmation and the staff's acceptance are separate steps.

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

- Understanding Arabic, Arabizi, English and French, in text and voice notes
- Service requests such as balance checks
- Broadcasts and team access
- Separate data for each company

## Built with

Next.js, React and TypeScript · Python and FastAPI · PostgreSQL · Celery and Redis · Keycloak · Docker Compose
