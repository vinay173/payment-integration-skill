# Payment Integration Skill Guide

A comprehensive guide for integrating payment gateways (Stripe, PayPal, Square) into your e-commerce platform with security best practices, code examples, and implementation strategies.

## Table of Contents

1. [Overview](#overview)
2. [Payment Providers](#payment-providers)
3. [Core Concepts](#core-concepts)
4. [Implementation Guide](#implementation-guide)
5. [Security Best Practices](#security-best-practices)
6. [Testing Strategies](#testing-strategies)
7. [Webhook Handling](#webhook-handling)
8. [Error Handling](#error-handling)

## Overview

Payment integration is critical for e-commerce platforms. This skill covers:
- **Multi-provider support** (Stripe, PayPal, Square)
- **PCI compliance** best practices
- **Webhook handling** for async events
- **Refund management** and transaction lifecycle
- **Error handling** and retry strategies
- **Security** protocols and token management

## Payment Providers

### Stripe
- **Best for**: SaaS, startups, flexible pricing
- **Key features**: Payment intents, subscriptions, dispute management
- **Documentation**: https://stripe.com/docs/api

### PayPal
- **Best for**: Global payments, established businesses
- **Key features**: Express checkout, recurring billing
- **Documentation**: https://developer.paypal.com/

### Square
- **Best for**: Retail, point-of-sale integration
- **Key features**: Inventory sync, Square ecosystem
- **Documentation**: https://developer.squareup.com/

## Core Concepts

### Payment Intent
A payment intent represents a customer's intent to pay. It manages the payment lifecycle and handles authentication.

### Tokenization
Store payment methods securely without handling raw card data. Always use tokenized payments to reduce PCI compliance scope.

### Webhooks
Async notifications for payment events (charge.completed, charge.failed, refund.created).

### Idempotency
Use idempotency keys to prevent duplicate charges if requests are retried.

### PCI Compliance
Never transmit raw card data through your servers. Use hosted payment forms or client-side tokenization.

## Implementation Guide

See `/docs/implementation/` for detailed guides:
- `stripe-setup.md` - Stripe integration steps
- `paypal-setup.md` - PayPal integration steps
- `square-setup.md` - Square integration steps

## Security Best Practices

See `/docs/security/` for guidelines on:
- Token management
- Environment variables
- HTTPS enforcement
- Rate limiting
- Input validation

## Testing Strategies

See `/docs/testing/` for:
- Mock payment responses
- Test credentials
- Integration test patterns
- Webhook simulation

## Webhook Handling

See `/docs/webhooks/` for:
- Event verification
- Idempotency
- Retry strategies
- Event routing

## Error Handling

See `/docs/errors/` for:
- Payment failure scenarios
- Recovery strategies
- User-facing messages
- Logging patterns

---

For code examples, see the `/examples/` directory.
For architecture decisions, see `/docs/ARCHITECTURE.md`.
