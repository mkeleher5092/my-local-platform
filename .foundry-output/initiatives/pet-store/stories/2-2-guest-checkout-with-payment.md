# Story 2.2: Guest checkout with payment

<!-- foundry-story: story_01a2334b-1048-7089-914f-5527610920c3 -->

Depends on: 2.1

## Story

A shopper can buy pet supplies as a guest, without creating an account.

## Acceptance Criteria

- Given a non-empty cart, when a shopper provides a shipping address and valid payment details and submits checkout, then an order is created and the cart is emptied. <!-- ac_01a2334b-1048-70aa-8090-15e14f56aea2 -->
- Given a non-empty cart, when payment fails, then the cart remains intact and an error is shown. <!-- ac_01a2334b-1048-7751-8849-d23f53e5867e -->
- Given an order was successfully placed, when checkout completes, then the shopper sees an order confirmation. <!-- ac_01a2334b-1048-7997-aea3-293c03796c95 -->

## Notes

Covers: FR-4

A sandbox/test-mode payment provider is enough; none has been chosen yet.
