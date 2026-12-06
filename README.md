# Nawylot

A trip-price watcher: you set a total budget, destinations (or "surprise me") and a date window, and it watches flights and stays around the clock and alerts you when a whole trip fits the budget.

**Solo project, MVP in progress (2026)**

<img src="docs/home.png" alt="Nawylot start screen: describe a trip in one sentence" width="100%">

## Problem

People want cheap trips but have no time to check prices every day. Existing alerts (Google Flights, Fly4free) track a single flight, not a whole trip within a budget.

## Solution

1. Checks flight prices for every combination in a watch, within API request limits.
2. Finds stays for the promising flights on the same dates.
3. Calculates the total cost (flight, stay, estimated baggage) and scores the deal against the route's price history.
4. Sends an alert when the trip fits the budget, with no duplicates, and again only after a real price drop.

## What makes it different

- **Total trip cost, not ticket price.** The budget covers the whole trip.
- **The user buys.** Booking goes through a partner link in one click. We never hold customers' money.
- **Clean architecture.** Domain logic, price sources, billing and notifications are separate packages, so a new price source or alert channel is a small change.
- **Built with AI agents.** Developed in autonomous Claude Code sessions working from a task list, with a log of every step.

## Screens

| A trip that fits the budget | The alert, by e-mail and WhatsApp |
|---|---|
| <img src="docs/deal.png" alt="Deal page with the full price breakdown"> | <img src="docs/alert-preview.png" alt="Alert preview for e-mail and WhatsApp"> |

## Stack

TypeScript · Next.js · Node.js worker · PostgreSQL, Drizzle · Stripe · pnpm monorepo · Vitest

## My role

Founder. Product, architecture and development.
