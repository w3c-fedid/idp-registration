# IdP Registration API

A proposal to extend [FedCM](https://w3c-fedid.github.io/FedCM/) to allow relying parties to accept any identity provider from an open federation, rather than from a closed set of identity providers.

**Spec:** https://w3c-fedid.github.io/idp-registration/

<img width="784" height="745" alt="IdP-3" src="https://github.com/user-attachments/assets/2aa4f45e-ea27-44df-a435-94ca092fce66" />

## Stage

This is a [Stage 1](https://github.com/w3c-fedid/Administration/blob/main/proposals-CG-WG.md) proposal.

## Champions

- @samuelgoto
- @aaronpk
- @anderspitman
- @ThisIsMissEm

## Participate

- https://github.com/w3c-fedid/idp-registration

# The problem

Web applications, or relying parties (RPs), use federated sign-in to authenticate users with an account they already have at an identity provider (IdP). FedCM lets the browser mediate this exchange: the RP lists the IdPs it accepts by their config URLs, and the browser shows the user's accounts at those IdPs.

This model assumes a **closed federation**: the RP knows in advance every IdP it accepts, and has a relationship with each of them.

In an **open federation**, any server that implements the federation's protocol can act as an IdP, and RPs accept all of them without a prior relationship. Examples:

- [IndieAuth](https://www.w3.org/TR/indieauth/): users are identified by a URL, e.g. `https://alice.example`.
- [AT Protocol](https://atproto.com/specs/handle): users are identified by a handle, e.g. `@alice.example`.
- [ActivityPub](https://www.w3.org/TR/activitypub/) servers: users are identified by an address, e.g. `alice@social.example`.
- [Solid](https://solid.github.io/webid-profile/): users are identified by a WebID.

Email works as an open federation in the same sense: an RP accepts an address at any mail domain.

Open-federation protocols typically ask the user to type an identifier (a URL, handle or address), so that the RP can discover the user's IdP from it. This requires users to know their identifier and to understand what the prompt is asking for.

OpenID 2.0 used this approach, which, according to one of its authors, [deployments declined by about half after their peak, as it became clear that average users did not know what to do with the OpenID prompt](https://x.com/DickHardt/status/1735056737844220279).

This proposal extends FedCM so that:

- an RP can request any IdP in an open federation, identified by a URL, without listing IdPs;
- the user can select an existing account without typing an identifier.


# The proposal

The browser keeps a list of the user's **identity providers**, registered by their origin, such as `https://bsky.social`. An RP can then request any registered IdP that belongs to a federation it accepts, without listing IdPs, and receive a verified identifier, such as a handle like `@alice.example` (defined by the [Handle Verification Protocol](https://samuelgoto.github.io/handle-verification/draft-goto-handle-verification.html), HVP) or an email address (defined by the [Email Verification Protocol](https://github.com/dickhardt/email-verification), EVP). The examples below use the atproto federation, whose IdPs issue verified handles.

**1. The IdP registers itself** after the user signs in, with the user's permission:

```js
await navigator.login.setStatus("logged-in", {
  accounts: [{ id: "1234", name: "Alice", handle: "@alice.example" }]
});
await IdentityProvider.register();
```

`register()` registers the origin of the top-level page that calls it, e.g. `https://bsky.social`. The browser reads everything it needs from the origin's `/.well-known/web-identity` file. (FedCM reads that file from the site, e.g. `sgo.to`; registered and resolved IdPs read it from their origin, e.g. `https://pds.sgo.to`, which is more flexible.)

```json
{
  "accounts_endpoint": "/accounts",
  "login_url": "/login",
  "vc_issuance_endpoint": "/issue",
  "jwks_uri": "/jwks.json",
  "formats": ["hvt+jwt"],
  "federations": ["https://atproto.com"],
  "branding": { "name": "Bluesky", "icons": [{ "url": "/icon.png" }] }
}
```

The IdP lists the federations it belongs to, and each federation's operator decides how the federation is presented to users, and what kind of token its RPs get. It publishes both at `/.well-known/federation-operator` on the federation's URL, e.g. `https://atproto.com/.well-known/federation-operator`:

```javascript
{
  // The kind of token that RPs in this federation get, in order of
  // preference. The browser picks the first one that the user's IdP issues.
  "formats": ["hvt+jwt"],

  // How the browser presents the federation, in the same format as an
  // IdP's branding in FedCM.
  "branding": {
    // e.g. "Save your Atmosphere account?" in the registration prompt, or
    // "Sign in with your Atmosphere account" in the account chooser
    "name": "Atmosphere",
    // e.g. shown next to the federation's name, or as a badge on each account
    "icons": [
      { "url": "https://atproto.com/icon-32.png", "size": 32 },
      { "url": "https://atproto.com/icon-64.png", "size": 64 }
    ],
    // e.g. for the account chooser's header or buttons
    "background_color": "#1185fe",
    "color": "#ffffff"
  }
}
```

Because every IdP in the federation (Bluesky, a self-hosted PDS, ...) is presented under the federation's branding, users see one recognizable "Atmosphere account", when they save it and when they sign in with it, rather than a list of IdPs they may not recognize.

The browser asks the user whether to save the IdP, presenting it with its federation's branding:

<img width="784" height="745" alt="Registration prompt" src="https://github.com/user-attachments/assets/18dc0958-65f6-4222-bf77-c9d10eb1e9b8" />

**2. The RP requests a federation** (a protocol or profile, identified by a URL) instead of specific IdPs:

```js
const credential = await navigator.credentials.get({
  identity: {
    providers: [{
      federation: "https://atproto.com",
      nonce: "..."
    }]
  }
});
```

The browser adds the registered IdPs that list that federation to FedCM's account chooser, alongside any IdPs that the RP names with a `configURL`, and shows their accounts, each with its identifier (here, its handle). It also lets the user type an identifier, such as a handle, in the account chooser, whose IdP the browser then adds too (see step 3). From then on, it's FedCM: what happens after the user selects an account is the same as for any other IdP (or Delegation, if the IdP has a `vc_issuance_endpoint`).

<img width="784" height="745" alt="Account chooser" src="https://github.com/user-attachments/assets/c4b9050d-95cd-439e-a7a5-013d0621d1a1" />

The federation's `formats` (see the operator file above) decide what kind of token the RP gets: here, a handle verification token. The operator picks formats that every RP in the federation can verify and that every IdP in it issues, and coordinates with them when it adds one.

**3. The user can type an identifier**, such as a handle, whose IdP isn't registered yet. The browser discovers the identifier's IdP (for a handle, by resolving it as HVP defines; for an email address, by looking up its domain's DNS record as EVP defines), and offers to register that IdP:

<img width="784" height="745" alt="Add another account" src="https://github.com/user-attachments/assets/99260e89-4e32-417d-96a7-45cb60b6dd8a" />

<img width="784" height="745" alt="IdP-2" src="https://github.com/user-attachments/assets/6ad59a1d-5b7b-497b-bc38-3100daa515b3" />

For example, a handle's IdP is resolved through the handle's DID document, which names it with a `HandleVerification` service. The browser does not need protocol-specific logic.

**4. The RP receives a verified identifier.** When the user selects an account, the browser asks the IdP for a token of the federation's format (here, a handle verification token), without revealing the RP to the IdP. The browser then verifies it, which, for a handle, means resolving the handle and checking that the IdP is the one the handle names. It binds the token to the RP's origin and nonce, and returns it to the RP, which verifies it the same way. That's what makes it safe to accept tokens from IdPs the RP has never heard of.

**Privacy.** A registered IdP receives no credentialed request that reveals the RP. Registration is by origin, and everything the browser fetches before the user picks an account is the same whichever RP is asking. As with FedCM's accounts endpoint, a registered IdP that colludes with the RP could correlate the timing of the accounts fetch; that's an accepted trade-off. See [Privacy considerations](https://w3c-fedid.github.io/idp-registration/#privacy).

# Relationship to Delegation

This proposal and [Delegation-oriented FedCM](https://github.com/w3c-fedid/delegation) are independent of each other, and compose:

* **Registration** is about *which* IdPs the browser offers: instead of naming IdPs with a `configURL` (a closed federation), the RP names a `federation`, and the browser offers the registered IdPs that belong to it (an open federation).
* **Delegation** is about *how* the browser gets a token from the IdP. In the mediation-oriented model of FedCM (two parties: the RP and the IdP, with the browser in the middle), the IdP's `id_assertion_endpoint` issues a token for the RP, and so learns who the RP is. In the delegation-oriented model (three parties: an issuer, the browser as a holder, and the RP as a verifier), the IdP's `vc_issuance_endpoint` issues a token that the browser binds to the RP, without the IdP learning who the RP is.

All of these are extensions of FedCM, and each can be used with or without the other:

| | Closed federation (`configURL`) | Open federation (`federation`) |
| :---- | :---- | :---- |
| **Mediation** (`id_assertion_endpoint`) | The RP names its IdPs, and each issues a token for the RP. | The RP names a federation, and the registered IdPs that belong to it issue tokens for the RP. |
| **Delegation** (`vc_issuance_endpoint`) | The RP names an issuer, which issues a token that the browser binds to the RP. | The RP names a federation, and the registered issuers that belong to it issue tokens that the browser binds to the RP. |

For example, an open federation could be made of IdPs that each have an `id_assertion_endpoint` (mediation), or of IdPs that each have a `vc_issuance_endpoint` (delegation). And an RP can invoke Delegation either by naming an issuer with a `configURL`, or by naming a `federation`.

This proposal doesn't depend on Delegation. The only place where it depends on a kind of identifier is when the user types one: the browser discovers its IdP as the identifier's protocol defines, e.g. by resolving a handle ([HVP](https://samuelgoto.github.io/handle-verification/draft-goto-handle-verification.html)) or by looking up an email domain's DNS record ([EVP](https://github.com/dickhardt/email-verification)).

# Alternatives considered

- **Registering through `navigator.login.setStatus()`.** A registration has to outlive the user's session, while login status changes every time the user signs in or out. Registration can also show a prompt, which wouldn't work for the `Set-Login` header.
- **Registering a handle instead of an IdP.** An earlier version registered the user's handle, e.g. `register("@alice.example")`. But what's being registered is the identity provider, not a specific credential, so `register()` takes the IdP. A typed handle still leads to registering its IdP.
- **Registering a config URL instead of an origin.** Registering an origin, and reading its endpoints from its well-known file, means the browser can find the same IdP whether it was registered, typed in as a handle, or named in a token's `iss`.
- **Passing the supported formats and federations in `register()`.** Listing them in the well-known file means an IdP doesn't need to register again when the list changes.

# Where things are

- Chrome and Firefox have expressed support ([example](https://github.com/fedidcg/FedCM/issues/240#issuecomment-1335421460)), and Chrome has [a prototype behind a flag](https://github.com/fedidcg/FedCM/issues/240#issuecomment-2004650817).
- Members of the IndieWeb and Solid communities have built prototype IdPs, RPs and protocol profiles, for example [FedCM for IndieAuth](https://indieweb.org/FedCM_for_IndieAuth).

# Open questions

The main open question is whether RPs will adopt it. When the user has no registered IdPs in the requested federation, the call shows nothing, so the cost to an RP of trying it is low.

Other open questions:

- **Accounts that fail verification.** The browser resolves the handle only after the user picks an account. What should it show if verification fails?

The spec tracks other open questions as inline issues.
