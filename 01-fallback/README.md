# Ethernaut #1 — Fallback

## Step 1 — Vulnerability

The `receive()` function does not check if the user's contribution is higher than the owner's. Because of this, a user can become the owner after making a small contribution and sending ETH to the contract.

## Step 2 — Root Cause

The `receive()` function changes the owner to `msg.sender` without proper checks. This allows anyone who has made a previous contribution to become the new owner by sending ETH to the contract.

## Step 3 — Exploit

The attacker first makes a small contribution using `contribute()`. After that, they send ETH directly to the contract, which triggers `receive()`. This makes them the new owner, allowing them to call `withdraw()`.

## Step 4 — Impact

After taking ownership of the contract, the attacker can call `withdraw()` to send all the ETH in the contract to their own address.

## Step 5 — Fix

The `owner = msg.sender` line should be removed from the `receive()` function. Ownership should only be changed through an authorized function.
