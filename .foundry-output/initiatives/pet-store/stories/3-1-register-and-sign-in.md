# Story 3.1: Register and sign in

<!-- foundry-story: story_01a2334b-1205-703c-9a43-48c4e9814025 -->

Depends on: 1.1

## Story

A shopper can register an account and sign in on a later visit, so they need not re-enter their details.

## Acceptance Criteria

- Given a new shopper, when they register with a unique email and password, then an account is created and they are signed in. <!-- ac_01a2334b-1205-77f9-ad3f-da543efa8b44 -->
- Given an existing account, when they sign in with correct credentials, then they are authenticated and returned to the store signed in. <!-- ac_01a2334b-1205-7fa7-8f4a-0f0e66393bc0 -->
- Given a shopper tries to register with an email already in use, when they submit, then registration fails with a clear error. <!-- ac_01a2334b-1205-7afe-a0cf-bf5d7c3eba07 -->

## Notes

Covers: FR-5

Passwords are stored hashed (NFR-1 baseline).
