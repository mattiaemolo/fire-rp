<p align="center">
  <img src="assets/social.png" alt="Fire RP — Store and Chat for a FiveM Community banner" width="100%">
</p>

# Fire RP — Store and Chat for a FiveM Community

Product store, Stripe and PayPal checkout, Discord login and live community chat.

| Status | Year | Role |
|---|---|---|
| Completed | 2025 | Developer |

## About

Fire RP is the web platform for a FiveM roleplay community. It has a product store with a cart, checkout through Stripe or PayPal, and Discord OAuth2 login, with a JWT kept in an HttpOnly cookie.

Prices are checked on the server before a payment session is created, and webhooks are checked for their signature. The API uses Helmet, CORS and rate limiting. Orders, discount codes and creator codes are handled in the backend.

The chat runs on Socket.io, with rooms, a rate limit, message filtering and a delete action for staff. An admin area manages products and orders.

## Highlights

- Server-side price check before Stripe or PayPal checkout starts
- Discord OAuth2 login with a JWT in an HttpOnly cookie
- Live chat over Socket.io, with rate limiting and staff message delete
- Admin area for products, orders, discount codes and creator codes
- Helmet, CORS, rate limiting and webhook signature checks on the API

## Stack

- Languages: TypeScript, CSS
- Tools: Next.js 14, React 18, Express 4, Prisma, MongoDB, Socket.io, Stripe, PayPal, Zustand, Tailwind CSS

## Previews

![Fire RP preview](previews/cover.webp)

## Notes

The source code is private. This repository is a showcase: a description, the feature list, the stack and screenshots.

---

More projects on the [GitHub profile](https://github.com/mattiaemolo).
