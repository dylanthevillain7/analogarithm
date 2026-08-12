# Analogarithm Protocol Specification

**Version:** 0.1 Draft
**Status:** Early Design
**Project:** Analogarithm

## 1. Purpose

Analogarithm is an open protocol for permanent, user-held ownership of digital media.

The goal of Analogarithm is to make purchasing digital media behave more like purchasing physical media.

When a person purchases a physical CD, Blu-ray, book, or other piece of media, continued access to that copy does not normally depend on the continued existence or permission of the retailer that sold it.

Analogarithm aims to provide the same fundamental property to digital media.

Once a user legitimately acquires a piece of media, continued access to that purchased version should not depend on:

* the continued existence of the original marketplace;
* continued operation of an authorization server;
* continued internet connectivity;
* future distribution agreements;
* future licensing disputes;
* changes made to later versions of the work;
* or continued permission from the original distributor.

The fundamental principle of Analogarithm is:

> **Online services may facilitate acquiring ownership, but they should not be required to exercise ownership.**

---

# 2. Core Principles

## 2.1 Permanent Ownership

A legitimate purchase grants the owner permanent access to the specific version of the work that was purchased.

A distributor must not be technically capable of remotely revoking an already completed purchase simply because its business relationship, licensing agreement, policies, or catalog later change.

## 2.2 Local-First

Purchased media must be capable of being stored locally on hardware controlled by the owner.

Examples include:

* computers;
* phones;
* external drives;
* home servers;
* and user-controlled backup systems.

Cloud storage may be supported, but it must not be required for continued access.

## 2.3 Offline Playback

Once ownership has been established and the required media and cryptographic material are available locally, playback should not require an internet connection.

A player must not need to contact Analogarithm, a marketplace, the creator, or an authorization server every time a work is opened.

## 2.4 Non-Revocability

A completed legitimate purchase must not contain a mechanism allowing a distributor to remotely disable that purchase.

## 2.5 Version Preservation

Ownership applies to a specific version of a work.

If a creator or distributor later:

* edits;
* remasters;
* replaces;
* censors;
* removes;
* or otherwise modifies

a work, those changes must not silently modify the copy already owned by the user.

A new revision should be treated as a distinct version.

## 2.6 Portability

Ownership must not be tied to one device or one application.

Users should be able to move their owned media between compatible devices and storage systems.

## 2.7 Application Independence

Analogarithm ownership must not depend on the official Analogarithm player.

The protocol and media format should be openly documented so independent developers can create compatible:

* players;
* wallets;
* libraries;
* marketplaces;
* backup tools;
* and other software.

If the original Analogarithm project disappears, compatible implementations should remain possible.

## 2.8 Open Protocol

The Analogarithm specification should be publicly documented and implementable without requiring permission from a central company.

The protocol is the project's foundation.

Official Analogarithm software should serve as a **reference implementation** of that protocol rather than being the sole authority over it.

---

# 3. System Overview

A basic Analogarithm ecosystem contains several logically separate components.

### Media Package

A portable package containing an encrypted copy of a digital work together with the information required to identify and verify it.

The underlying media should use established formats wherever practical, such as FLAC for audio or established video formats.

Analogarithm should not invent new audio or video codecs unnecessarily.

Instead, Analogarithm defines how existing media is packaged, identified, authenticated, and associated with ownership.

### Wallet

A user-controlled cryptographic wallet containing the information necessary to establish and exercise ownership.

The wallet may contain:

* the user's private cryptographic identity;
* ownership credentials;
* wrapped media keys;
* transfer information;
* and other small cryptographic records.

The wallet should **not need to contain the media itself.**

The wallet and media library are intentionally separate.

### Player

Software capable of:

1. reading an Analogarithm media package;
2. communicating with a compatible wallet;
3. verifying the required ownership information;
4. obtaining the necessary local decryption capability;
5. decrypting the media locally;
6. and passing the resulting media to an appropriate playback engine.

The official Analogarithm player is only one implementation.

### Marketplace

A service through which creators or distributors may sell Analogarithm-compatible media.

A marketplace facilitates acquisition.

It must not become permanently necessary for playback.

A marketplace could disappear after a completed purchase without destroying the owner's ability to use that purchase.

---

# 4. Media Package

An Analogarithm media package should contain, at minimum:

* encrypted media data;
* a unique identifier for the work;
* a unique identifier for the specific version;
* creator information;
* title and descriptive metadata;
* format information;
* cryptographic integrity information;
* and a creator or distributor signature where applicable.

Conceptually, the package behaves somewhat like a structured encrypted archive.

The exact container format remains to be determined.

The encrypted media package itself should be freely movable.

A user may copy it between:

* computers;
* phones;
* external drives;
* NAS devices;
* personal cloud storage;
* backup media;
* or other storage.

Possession of the encrypted package alone should not necessarily provide access to its contents.

---

# 5. Ownership and Cryptographic Keys

Analogarithm should use established, publicly reviewed cryptographic techniques rather than inventing new cryptography.

A likely model is hybrid encryption.

Each work or media package may have its own randomly generated symmetric media key.

The media itself is encrypted using that key.

The media key can then be protected in a way associated with the legitimate owner's cryptographic identity.

This provides separation between:

**Media**

The potentially large encrypted files.

and:

**Ownership material**

The relatively small cryptographic information held by the user's wallet.

The exact cryptographic algorithms and ownership credential format are intentionally unspecified in version 0.1.

---

# 6. Purchase Flow

A basic purchase should conceptually work as follows:

1. A creator or distributor publishes an Analogarithm-compatible work.
2. The user purchases the work through a compatible marketplace.
3. The marketplace establishes the user's ownership.
4. The user receives or downloads the encrypted media package.
5. The user's wallet receives the cryptographic material required to exercise ownership.
6. The transaction completes.
7. Continued playback no longer requires the marketplace.

After completion, loss of access to the original marketplace must not invalidate the user's existing purchase.

---

# 7. Playback Flow

Playback should be local whenever possible.

A conceptual playback operation is:

1. The user selects an Analogarithm media package.
2. The player reads the package metadata.
3. The player requests the appropriate capability from the user's wallet.
4. The wallet verifies that it contains valid ownership material.
5. The necessary media key is made available securely to the playback process.
6. The media is decrypted locally.
7. The media is played using a compatible playback engine.

No network connection should be required for normal playback of legitimately owned media.

---

# 8. Multiple Devices

A user should be able to use legitimately owned media on multiple devices that they control.

The media files themselves may simply be copied between devices.

Wallet access may be transferred or restored through secure user-controlled mechanisms.

The protocol should not force users to repurchase media simply because they:

* replace a computer;
* buy a new phone;
* reinstall an operating system;
* or move their library to different storage.

The exact device authorization model remains an open design question.

---

# 9. Wallet Backup and Recovery

Permanent ownership is meaningless if losing one computer permanently destroys a user's library.

Analogarithm must therefore support wallet recovery.

However, recovery should not require surrendering control of the wallet to Analogarithm or another central authority.

Potential recovery methods include:

* encrypted local backups;
* external-drive backups;
* user-controlled cloud backups;
* recovery phrases;
* multiple-device recovery;
* and potentially social recovery.

An Analogarithm-operated cloud backup service may eventually exist as an optional convenience service.

If offered, such a service should use client-side encryption so that the service stores encrypted data that it cannot independently use to access the user's media.

Users must remain free to use other backup methods.

---

# 10. Lending

Physical ownership allows an owner to lend an object to another person.

Analogarithm should investigate a digital equivalent.

The desired conceptual behavior is:

1. Owner A owns a work.
2. Owner A initiates a loan to User B.
3. User B temporarily receives the ability to use that work.
4. During the active loan, Owner A may temporarily lose the ability to use that ownership credential.
5. When the loan ends, access returns to Owner A.

This attempts to model lending a physical object rather than simply duplicating it.

Because preventing contradictory ownership states is difficult when every participant is completely offline, Analogarithm may require temporary network connectivity when ownership state changes.

Normal playback should remain offline.

A useful design principle is therefore:

> **Connectivity may be required to change ownership state, but not to exercise established ownership.**

The exact lending protocol remains an open question.

---

# 11. Permanent Transfer and Resale

A future Analogarithm version may allow an owner to permanently transfer ownership to another user.

Conceptually:

1. Owner A initiates a transfer.
2. Ownership is transferred to User B.
3. User B receives the necessary ownership credential.
4. Owner A's previous ownership credential becomes invalid for future ownership claims.
5. User B becomes the recognized owner.

This could potentially enable legitimate resale of digital media.

The technical, contractual, and legal implications of digital resale require substantial further research.

---

# 12. Creator Rights

Analogarithm is intended to strengthen consumer ownership without eliminating creator rights.

Creators should retain control over whether they initially publish a work through Analogarithm-compatible distribution.

The protocol should support reliable attribution and cryptographic verification of authentic releases.

Possible future features may include creator-defined resale royalties or other compensation mechanisms, but these should be considered carefully and must not undermine the protocol's core promise of permanent ownership.

---

# 13. Threat Model and Piracy

Analogarithm does not claim that digital piracy can be made impossible.

Any system capable of ultimately presenting media to a human can potentially be copied or captured by a sufficiently determined user.

Therefore, Analogarithm should not sacrifice legitimate ownership in pursuit of theoretically perfect DRM.

The objective is instead to:

* prevent trivial unauthorized access to encrypted packages;
* protect legitimate ownership credentials;
* make normal unauthorized copying inconvenient;
* preserve creator authenticity;
* and provide paying users with a better ownership experience.

Security mechanisms must not quietly recreate the revocable DRM systems that Analogarithm is intended to replace.

---

# 14. Project Independence

A core test of the protocol is the following scenario:

> **If the Analogarithm organization permanently disappeared tomorrow, could users still access the media they already own?**

The long-term answer must be **yes**.

This means:

* the specification must be public;
* the format must be documented;
* playback must not require Analogarithm servers;
* wallets must be recoverable independently;
* compatible software must be independently implementable;
* and users must retain the information necessary to exercise existing ownership.

---

# 15. Non-Goals for Version 0.1

Version 0.1 does not attempt to solve every problem.

The initial specification does not need to define:

* a global streaming competitor;
* a cryptocurrency;
* a blockchain;
* a custom audio codec;
* a custom video codec;
* perfect piracy prevention;
* every possible resale model;
* every possible licensing arrangement;
* or support for every media type.

The first implementation may focus exclusively on music.

---

# 16. Initial Reference Implementation

A minimal proof of concept could support:

**One creator.
One album.
One marketplace implementation.
One wallet implementation.
One desktop player.**

The prototype should demonstrate that:

1. an artist can package an album;
2. a user can acquire it;
3. the encrypted album can be downloaded;
4. ownership information can be stored in the user's wallet;
5. the album can be played locally;
6. the album can be moved to another user-controlled storage location;
7. playback continues without the marketplace;
8. and the system continues functioning offline after acquisition.

This would demonstrate the central Analogarithm idea without attempting to build an entire media ecosystem immediately.

---

# 17. Open Questions

The following questions remain intentionally unresolved.

### Identity

How is a user's cryptographic identity created?

Can a user have multiple identities?

### Device Management

How does a user securely authorize a new device?

Should there be any practical limit on devices controlled by the same owner?

### Recovery

What happens when a user loses every device containing their wallet?

How should recovery phrases work?

Should social recovery be supported?

### Lending

How is a loan represented?

Can lending work completely offline?

How is a loan returned?

What happens if the borrower's device remains permanently offline?

### Resale

How can permanent ownership transfer be implemented without creating contradictory ownership records?

Does transfer require an online network?

### Privacy

How can ownership be verified without creating a public database containing a complete history of everything a person owns?

### Creator Authentication

How does the protocol prove that a release actually came from the claimed creator or publisher?

### Media Keys

Should encryption keys exist per file, per album, per edition, or using another hierarchy?

### Marketplaces

What minimum requirements must a marketplace follow to call itself Analogarithm-compatible?

### Cryptography

Which established algorithms and libraries should become mandatory parts of the standard?

This decision should be made only after the ownership model is sufficiently defined and reviewed by people with appropriate cryptographic expertise.

---

# 18. Guiding Test

Every major design decision should be evaluated against one question:

> **Does this make digital ownership behave more like owning the physical object, without unnecessarily sacrificing the advantages of digital media?**

If a feature makes Analogarithm dependent on a particular company, server, marketplace, or application indefinitely, that feature should be reconsidered.

Analogarithm exists to make the user's ownership outlive the infrastructure through which that ownership was acquired.
