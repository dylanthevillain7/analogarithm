# Analogarithm

> **An open protocol for permanent, user-held ownership of digital media.**

Analogarithm is an experimental open-source project exploring a simple idea:

**If you buy digital media, you should be able to actually own it.**

Today, purchasing a movie, album, book, or other digital work often means receiving long-term access through a particular platform rather than possessing an independent copy. That access may depend on the platform continuing to operate, maintaining distribution rights, and continuing to authorize the user's account.

Analogarithm aims to explore an alternative.

The goal is to create an open protocol that allows digital media to be purchased, stored locally, backed up, moved between devices, and used without requiring continued permission from the marketplace that originally sold it.

## Core Idea

Analogarithm separates three things:

* **Media** — encrypted files stored wherever the owner chooses.
* **Ownership** — cryptographic credentials held in a user-controlled wallet.
* **Software** — open implementations that can interpret the protocol, including players, wallets, marketplaces, and creator tools.

A marketplace may be needed to acquire a work, but it should not be required forever afterward.

Once a legitimate purchase is completed, the owner should be able to continue accessing that specific version of the work even if the original marketplace, distributor, or Analogarithm itself eventually disappears.

## Design Goals

Analogarithm is being designed around several principles:

* Permanent, non-revocable ownership
* Local-first storage
* Offline playback
* User-controlled backups
* Device portability
* Preservation of purchased versions
* Open and independently implementable standards
* No permanent dependency on a single company, marketplace, server, or application
* Future support for concepts such as lending and ownership transfer

## What Analogarithm Is Not

Analogarithm is not intended to be a new streaming service.

It is not a cryptocurrency project, and the protocol does not inherently require a blockchain.

It is also not an attempt to create unbreakable DRM.

The project is instead exploring how established cryptography and open standards can be used to give legitimate purchasers meaningful control over the digital media they buy.

## Current Status

**Early design — Protocol Specification v0.1**

The project is currently focused on defining the ownership model and protocol before building a full implementation.

The initial proof of concept will likely focus on music and demonstrate a minimal end-to-end system:

**Creator → Purchase → Wallet → Local Media → Offline Playback**

See [`SPEC.md`](SPEC.md) for the current protocol design.

## Guiding Principle

> **Online services may facilitate acquiring ownership, but they should not be required to exercise ownership.**

The long-term goal is simple:

**Your media should outlive the service that sold it to you.**
