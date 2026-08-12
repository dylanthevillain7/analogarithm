# Analogarithm Purchase Flow Blueprint

**Version:** 0.1 Draft
**Status:** Design Exploration
**Related Specification:** `SPEC.md`

## 1. Purpose

This document defines the expected behavior of a basic purchase made through an Analogarithm-compatible marketplace.

The purchase process should establish permanent digital ownership while ensuring that continued access to the purchased media does not depend on the marketplace that originally sold it.

The central rule is:

> **The marketplace facilitates the purchase. It does not remain the gatekeeper afterward.**

---

## 2. Participants

A basic purchase involves four components:

### Creator / Publisher

Provides the original media and authorizes its distribution.

### Marketplace

Provides discovery, payment, and delivery of the purchase.

The marketplace may be operated by anyone implementing the Analogarithm protocol.

### Buyer Wallet

Represents the buyer's cryptographic identity and stores the information necessary to exercise ownership.

### Media Package

Contains the encrypted media and associated metadata.

The media package and ownership credentials are separate.

---

## 3. Before the Purchase

Before a work can be sold, the creator or publisher prepares an Analogarithm-compatible release.

The release is assigned:

* a unique work identifier;
* a unique version identifier;
* title and creator metadata;
* integrity information;
* an encrypted media package;
* and information necessary to verify that the release is authentic.

The specific version being sold must be identifiable.

For example, an original 2026 release and a later 2030 remaster should be considered separate versions.

---

## 4. Buyer Identity

Before purchasing, the buyer must have an Analogarithm-compatible wallet.

The wallet establishes a cryptographic identity for the buyer.

The marketplace should only receive the information necessary to complete the transaction.

The buyer's private key must never be given to the marketplace.

---

## 5. Purchase Request

The buyer chooses a work and selects **Buy**.

The marketplace displays information including:

* the work;
* the specific version;
* the creator or publisher;
* the price;
* and the ownership rights associated with the purchase.

The buyer completes payment using whatever payment system the marketplace supports.

Payment processing itself is outside the core Analogarithm protocol.

---

## 6. Establishing Ownership

After successful payment, the system creates ownership material associated with:

* the purchased work;
* the specific version;
* the buyer's cryptographic identity;
* and any information necessary to verify that the acquisition was legitimate.

The buyer's wallet receives the information necessary to exercise that ownership.

The marketplace does **not** receive the buyer's private key.

Once the transaction has been finalized, the marketplace must not possess a mechanism that can arbitrarily revoke the buyer's completed ownership.

---

## 7. Media Delivery

The buyer receives access to the encrypted media package.

The package may initially be downloaded from the marketplace, a creator-operated server, or another compatible distribution system.

After downloading it, the buyer may store copies wherever they choose, including:

* their computer;
* their phone;
* an external drive;
* a home server;
* a NAS;
* personal cloud storage;
* or backup media.

The encrypted package itself does not need to be secret.

Ownership is determined by possession of the appropriate cryptographic material, not by preventing the encrypted file from being copied.

---

## 8. Purchase Completion

A purchase is considered complete only when the buyer possesses everything required for independent future access.

At minimum, the buyer should possess:

**1. The media package**

or have the ability to download and preserve it.

**2. The ownership material**

stored through their wallet.

**3. The ability to recover their wallet**

through a user-controlled backup mechanism.

After these conditions are satisfied, continued playback must not depend on the marketplace.

---

## 9. After the Marketplace Disappears

Consider the following scenario:

A user purchases an album.

Five years later, the marketplace permanently shuts down.

The user still has:

* the encrypted album;
* their wallet;
* their ownership material;
* and compatible Analogarithm software.

The album must still play.

No authorization server operated by the original marketplace should be necessary.

This scenario is a fundamental compatibility test for Analogarithm.

---

## 10. Moving the Purchase to Another Device

Suppose the buyer purchases an album on a desktop computer but later wants to listen on a phone.

The buyer should be able to:

1. copy the encrypted media package to the phone;
2. securely make their wallet or relevant ownership capability available on the phone;
3. open the album using a compatible player;
4. and play it without contacting the original marketplace.

The exact wallet synchronization mechanism remains to be designed.

---

## 11. Re-Downloading Media

A marketplace may optionally allow previous customers to re-download purchased media.

This is a convenience service rather than a requirement for ownership.

If the marketplace disappears, locally preserved copies must continue functioning.

Other future distribution systems could potentially provide the same encrypted package because possession of the encrypted package alone does not establish ownership.

This creates the possibility of separating **media availability** from **ownership authorization**.

---

## 12. Updates and New Versions

A creator may release a new version of an existing work.

The new release must not silently replace the version already owned by previous buyers.

For example:

**Version A — Original Release**

A user purchases Version A and permanently retains it.

**Version B — Remaster**

The creator later publishes Version B.

Version B may be offered separately or provided as an optional upgrade.

Version A remains usable by its existing owner.

---

## 13. Refunds

Refunds introduce a difficult ownership question.

Physical media provides a useful analogy: normally, receiving a refund requires returning the purchased object.

An Analogarithm-compatible refund may therefore require the buyer to voluntarily relinquish the ownership credential.

However, digital information can potentially be copied before relinquishment.

The exact refund mechanism is therefore unresolved and requires further design.

---

## 14. Privacy

A purchase system should reveal as little unnecessary information as possible.

The protocol should not inherently require a publicly searchable record containing every work owned by every user.

Marketplaces may need transaction records for legal, accounting, payment, or tax purposes, but these marketplace requirements should remain separate from the minimum information required by the ownership protocol.

---

## 15. Security Principle

Analogarithm should assume that determined users may eventually find ways to copy playable media.

The purchase protocol therefore should not destroy legitimate ownership rights in an attempt to create theoretically perfect DRM.

Security should instead protect:

* private wallet keys;
* ownership credentials;
* authentic creator releases;
* encrypted media;
* and the integrity of ownership transactions.

---

## 16. Successful Purchase Test

An Analogarithm purchase implementation passes the basic test if the following scenario works:

1. Alice creates an Analogarithm wallet.
2. Alice purchases an album from Marketplace A.
3. Alice downloads the encrypted album.
4. Alice's wallet receives the necessary ownership material.
5. Alice disconnects from the internet.
6. Alice plays the album.
7. Marketplace A permanently shuts down.
8. Alice can still play the album.
9. Alice copies the album to another device she controls.
10. Alice restores or transfers the necessary wallet capability.
11. Alice can still play the album.

If step 8 becomes impossible simply because Marketplace A disappeared, the implementation has violated a core Analogarithm principle.

---

## 17. Open Questions

The purchase flow still leaves several important questions:

* What exactly constitutes an ownership credential?
* Who cryptographically signs a completed purchase?
* How does the wallet receive the media decryption capability?
* How does a new device become trusted?
* How does wallet recovery work?
* Can one owner authorize several personal devices?
* How are fraudulent ownership credentials detected?
* What information must marketplaces retain?
* How are refunds handled?
* How does permanent resale work?
* How does lending temporarily modify ownership state?
* How can ownership changes be coordinated without making playback dependent on a central server?
* Should creators sign releases independently from marketplaces?
* How should re-downloads work when the original marketplace disappears?

These questions should be resolved progressively rather than assumed in advance.

---

## 18. Design Rule

When evaluating future purchase-system designs, use the following test:

> **A marketplace should be necessary to complete a purchase, but unnecessary to continue owning it.**

That distinction is central to Analogarithm.
