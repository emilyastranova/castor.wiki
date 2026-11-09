People can sign in to Castor with your identity provider instead of a Castor password, using OpenID Connect. That covers Okta, Microsoft Entra ID, Google, Keycloak, Authentik, GitLab, Dex and any other OpenID Connect provider. Admins set it up in **Settings → Sign-on**.

## Adding a provider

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

## Who can sign in, and as what

The first time someone signs in through a provider, Castor makes them an account:
- **Username:** their `preferred_username`, or the part of their email before `@`. A number is added if the name is taken.
- **Display name:** their name.
- **Email:** their email, if the provider says it's verified.
- **Role:** the provider's **Role for new accounts**, viewer by default.

New accounts belong to no project until someone adds them (Members on a project's board menu).

To limit who can sign in:
- **Only these email domains:** the email must be verified by the provider and end in one of them.
- **Only these groups:** the person must be in at least one. Groups are read from the **Groups claim** (`groups` by default), from the token or, failing that, from the provider's UserInfo endpoint.

**Groups to roles** maps provider groups to Castor roles. When there are any mappings, a person's role follows their groups every time they sign in: the highest matching role, or the role for new accounts when none match. The last active admin is never demoted this way.

Castor [groups](People-and-Notifications#groups) can follow provider groups too: give a group a **Sign-on group**, and each sign-in adds people to it or removes them from it to match the provider.

## Linking existing accounts

With **Link to an existing account with the same email** on, someone signing in for the first time is linked to the Castor account that has their email, but only if the provider says the email is verified. Otherwise they get a new account. After the first sign-in, the link is by the provider's own id for them, so it holds even if their email changes.

Only admins set emails, in **Settings → Users**, and each email can belong to one account. Letting people choose their own would let someone claim a colleague's sign-on.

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
- **Redirects:** after signing in, Castor only goes to a page on its own site.
- **The client secret** is kept encrypted in the vault.

## Troubleshooting

When a sign-in fails, the sign-in page says why, for example "the provider refused the sign-in: invalid_client" or "accounts from that email domain can't sign in". Common causes:

- **`redirect_uri` mismatch at the provider:** register exactly the URI Castor shows, and check `CASTOR_PUBLIC_URL`.
- **"couldn't reach …/.well-known/openid-configuration":** the server can't reach the issuer. Check DNS and firewalls from the server container.
- **"the provider says its issuer is …":** use the issuer exactly as the provider's configuration states it.
- **No groups:** add the `groups` scope, or set the provider to include groups in the ID token, and check the **Groups claim** name.
