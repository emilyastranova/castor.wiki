People can sign in to Castor with your identity provider instead of a Castor password, using OpenID Connect or SAML 2.0. That covers Okta, Microsoft Entra ID, Google, Keycloak, Authentik, GitLab, Dex, ADFS, Shibboleth and any other OpenID Connect or SAML provider. Admins set it up in **Settings → Sign-on**. Where a provider offers both, OpenID Connect is simpler to set up.

## Adding an OpenID Connect provider

1. In the provider, create an application (often called a "client"; Okta and Entra ID call it an "app registration"). Choose a web app with the authorization code flow, and set its redirect (callback) URI to the one Castor shows:

   ```
   https://castor.example.com/api/auth/sso/<id>/callback
   ```

   The URI is built from `CASTOR_PUBLIC_URL`, so set that to the address people use (see [Configuration](Configuration)).
2. In Castor, **Settings → Sign-on → Add provider**:
   - **Name**: shown on the sign-in button ("Continue with Okta").
   - **Id**: a short name used in the redirect URI.
   - **Issuer**: the provider's issuer URL, such as `https://login.example.com/realms/main` or `https://login.microsoftonline.com/<tenant>/v2.0`. Press **Test** to check that Castor can read its `/.well-known/openid-configuration`.
   - **Client ID** and **Client secret** from the provider. The secret is kept in the [vault](Variables-and-the-Vault) and never shown again; leave it empty for a public client.
   - **Scopes**: `openid email profile` by default. Add `groups` if your provider needs it to send groups.
3. The provider appears on the sign-in page as **Continue with …**.

The server talks to the provider directly to read its configuration, swap codes for tokens, and fetch its signing keys, so the issuer URL must work from the Castor server as well as from people's browsers.

## Adding a SAML provider

1. In Castor, **Settings → Sign-on → Add provider**, and choose **SAML 2.0**. Give it a **Name** (on the sign-in button) and an **Id** (in Castor's addresses).
2. The box **Give these to the identity provider** has Castor's side:
   - **Metadata URL**: most providers can read everything from it (it works once the provider is added in Castor).
   - **Entity ID (audience)** and **Assertion consumer service (ACS) URL**, for providers that want them typed in: `https://castor.example.com/api/auth/sso/<id>/saml/acs`.

   In the provider, create a SAML application with these. Have it **sign the assertion** (or the whole response) and **not encrypt** it. Like the OpenID Connect redirect URI, these come from `CASTOR_PUBLIC_URL`.
3. Back in Castor, under **The identity provider**, give its **Metadata URL** and press **Load**, or **Paste the metadata XML**. Castor fills in its **Entity ID**, **Single sign-on URL** (the HTTP-Redirect binding) and **Signing certificates**. You can also type them in and add a certificate by hand (PEM, or the base64 a console shows).
4. Have the provider send these attributes (most do by default):
   - an **email** (`email`, `mail`, or the usual URI forms);
   - a **name** (`displayName`, or given name and surname);
   - optionally a **username** (`uid`, `username`);
   - **groups**, if you want roles or groups to follow them. Set **Groups attribute** to its name: `groups`, `memberOf`, or Entra ID's `http://schemas.microsoft.com/ws/2008/06/identity/claims/groups`.

Each certificate shows when it expires (in red within 30 days) and its SHA-256 fingerprint. When the provider changes its certificate, press **Load** again, or add the new one next to the old: a response signed with either is accepted.

Under **Who the person is, and Castor's entity ID**:
- **NameID format to ask for**: persistent is best. A transient NameID changes at every sign-in, so Castor refuses it unless a **Subject attribute** is set.
- **Subject attribute**: an attribute to know people by instead of the NameID.
- **Email**, **Name** and **Username attribute**: when your provider uses other names.
- **Castor's entity ID**: when the provider already knows Castor by another one.

**The provider's email addresses are verified** is on by default. Turn it off if people can set their own email at the provider; allowed domains and linking by email then won't trust it.

People sign in from Castor's sign-in page. Signing in from the provider's own portal (IdP-initiated) isn't supported: Castor only accepts a response to a sign-in it started. Single logout isn't supported either; signing out of Castor signs out of Castor only.

The Castor server never has to reach a SAML provider during sign-in; only **Load** fetches the metadata URL.

## Who can sign in, and as what

The first time someone signs in through a provider, Castor makes them an account:
- **Username:** their `preferred_username`, or the part of their email before `@`. A number is added if the name is taken.
- **Display name:** their name.
- **Email:** their email, if the provider says it's verified.
- **Role:** the provider's **Role for new accounts**, viewer by default.

New accounts belong to no project until someone adds them (Members on a project's board menu).

To limit who can sign in:
- **Only these email domains:** the email must be verified by the provider and end in one of them.
- **Only these groups:** the person must be in at least one. Groups are read from the **Groups claim** (`groups` by default), from the token or, failing that, from the provider's UserInfo endpoint. For SAML they're the **Groups attribute** in the assertion.

**Groups to roles** maps provider groups to Castor roles. When there are any mappings, a person's role follows their groups every time they sign in: the highest matching role, or the role for new accounts when none match. The last active admin is never demoted this way.

Castor [groups](People-and-Notifications#groups) can follow provider groups too: give a group a **Sign-on group**, and each sign-in adds people to it or removes them from it to match the provider.

## Linking existing accounts

With **Link to an existing account with the same email** on, someone signing in for the first time is linked to the Castor account that has their email, but only if the provider says the email is verified. Otherwise they get a new account. After the first sign-in, the link is by the provider's own id for them, so it holds even if their email changes.

Only admins set emails, in **Settings → Users**, and each email can belong to one account. Letting people choose their own would let someone claim a colleague's sign-on.

## The sign-in button

Each provider's button can look like its brand. In the provider's settings, **Its button** shows a live preview:

- **Words**: what the button says; empty is "Continue with *name*", and `{name}` stands for the provider's name.
- **Style**: Castor's look (follows the theme), **Filled with a colour**, or **Outlined in a colour**. Pick the colour with the swatch or type it as `#rrggbb`. On a filled button the words' colour is worked out (white when it's readable, else black) unless you set one. The editor warns when a colour would be hard to read on light or dark themes.
- **Logo**: a Material Symbols **icon** (by name: `key`, `shield_person`, `badge`…), **a square logo** before the words, **a wordmark** (a horizontal logo instead of the words; the words are still what screen readers say), or **words only**. Logos are SVG, PNG, WebP, JPEG or GIF up to 512 KB, uploaded once the provider is added; a second one for dark themes is optional. They're served to the sign-in page publicly, and with a policy that lets nothing in them load or run.

With more than one provider, the arrows on **Settings → Sign-on** set the order of the buttons.

### The sign-in page

Under **The sign-in page** on **Settings → Sign-on**:

- **Message**: a line or two over the buttons ("Sign in with your Acme account. Trouble? Ask the service desk.").
- **Go straight to**: people are sent to that provider without seeing the sign-in page at all. The page still shows after someone signs out (so they aren't signed straight back in), when sign-on comes back with an error, and at `/login?local`, so there's always a way to another provider or a password.
- **Tuck the password form behind "Sign in with a password"**: the buttons come first, and the form opens from a link (it's always open when there's no provider to offer).

Over the API: `branding` on `/api/sso-providers` (`label`, `style`, `color`, `text_color`, `logo`, `symbol`), `PUT`/`DELETE /api/sso-providers/{id}/logo?variant=light|dark`, `POST /api/sso-providers/order`, and the settings `sso_redirect`, `sign_in_message` and `password_form`.

## Turning password sign-in off

In **Settings → Sign-on**, **Password sign-in** can be turned off, so people sign in only through a provider. To make sure nobody gets locked out, Castor allows it only when:
- a provider is turned on, and
- you have signed in through a provider yourself.

If a provider stops working, turn passwords back on from the server's shell:

```bash
docker compose exec server castor-admin password-login on
```

If no provider is enabled, password sign-in works whatever the setting.

## How it's protected

- **Code flow with PKCE, `state` and `nonce`:** the sign-in uses the authorization code flow. The values that tie the round trip together are kept in a short-lived, signed cookie.
- **Checking the `id_token`:** it's verified against the keys the provider publishes, with asymmetric algorithms only (no `none`, no shared-secret algorithms). Castor also checks the issuer, the audience (your client ID), the expiry and the nonce.
- **SAML responses:** the XML signature is checked against the certificates you gave (with SignXML; SHA-1 isn't accepted), and only what the signature covers is read. Castor also checks that there is exactly one assertion, no DTD, the issuer, the audience (Castor's entity ID), the recipient and destination (the ACS URL), the times, and that it answers the sign-in this browser started. Each response works once.
- **Redirects:** after signing in, Castor only goes to a page on its own site.
- **The client secret** is kept encrypted in the vault.

## Troubleshooting

When a sign-in fails, the sign-in page says why, for example "the provider refused the sign-in: invalid_client" or "accounts from that email domain can't sign in". Common causes:

- **`redirect_uri` mismatch at the provider:** register exactly the URI Castor shows, and check `CASTOR_PUBLIC_URL`.
- **"couldn't reach …/.well-known/openid-configuration":** the server can't reach the issuer. Check DNS and firewalls from the server container.
- **"the provider says its issuer is …":** use the issuer exactly as the provider's configuration states it.
- **No groups:** add the `groups` scope, or set the provider to include groups in the ID token, and check the **Groups claim** name.

For SAML:
- **"the response's signature didn't check out":** the certificate in Castor isn't the one the provider signs with (load the metadata again), or the provider signs with SHA-1; switch it to SHA-256.
- **"the response isn't signed":** have the provider sign the assertion or the response.
- **"the assertion is encrypted":** turn assertion encryption off for Castor.
- **"the assertion is for another service" or "isn't addressed to this Castor":** the entity ID or ACS URL at the provider differs from the ones Castor shows; check `CASTOR_PUBLIC_URL`.
- **"transient NameID":** ask for a persistent NameID, or set a subject attribute.
- **"a sign-in that wasn't started in this browser":** the sign-in was started from the provider's portal, or took more than 10 minutes. Start it from Castor's sign-in page.
- **"isn't valid yet" or "has expired":** the server's clock is off by more than a minute and a half.
