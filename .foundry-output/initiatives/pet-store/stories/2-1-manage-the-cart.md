# Story 2.1: Manage the cart

<!-- foundry-story: story_01a2334b-0eb8-7608-9b81-ad34a5677314 -->

Depends on: 1.3

## Story

A shopper can add, change the quantity of and remove variants in their cart, so they control what they are about to buy.

## Acceptance Criteria

- Given a shopper adds a variant that is already in the cart, when they click Add to Cart again, then its quantity increases rather than creating a duplicate line. <!-- ac_01a2334b-0eb9-7720-b965-b8fd55c3287e -->
- Given a cart line exists, when the shopper changes its quantity, then the cart total updates to reflect the new quantity. <!-- ac_01a2334b-0eb9-739f-b29f-7c6bc66fcc78 -->
- Given a cart line exists, when the shopper removes it, then it no longer appears in the cart and the total updates accordingly. <!-- ac_01a2334b-0eb9-7f5d-8e13-387f273763c2 -->

## Notes

Covers: FR-3
