
# Behaviour-based activation journey: PostHog → n8n → Brevo

An automated CRM workflow I built for an early-stage EdTech start-up, ahead of their launch.
Messages are triggered by what users actually do in the product, not by a fixed timer.

![n8n activation workflow](Workflow.png)

## The problem
Many new users sign up but never start their first lesson, or stop after the first one.

## How it works
Three tools, each with one job:

- **PostHog** tracks what users do in the product, like "signed up" or "started a lesson".
- **n8n** checks the behaviour and decides who needs a message.
- **Brevo** stores the contact and sends the message.

## The journeys
1. **Activation:** signed up, but didn't start the first lesson → a reminder to help them get started.
2. **After the first lesson:** finished it, but didn't continue → a message to bring them back to the next one.
3. **Early win-back:** inactive for 7 days → a short win-back message.

## Guardrails
- Consent is checked before every send.
- A frequency cap, so nobody gets too many messages.
- Retries if a step fails, and an error path that stops the run instead of sending something broken.
- A holdout group from the start, to measure the real effect of each journey.

## Setup
n8n is self-hosted with Docker.

## Status
The main reminder path is built and tested. The product hasn't launched yet, so there are no results to share.
