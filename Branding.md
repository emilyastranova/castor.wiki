Put your company's name and logos where people see Castor: the sign-in page, the top of the navigation rail, browser tabs and the installed app, and timeline exports, with your clients' logos on their projects' exports. Admins set it in **Settings → Branding**. Colours, type and size are a [theme](Themes); this is the name and the pictures.

## Name

- **Company or team name** replaces "Castor" in browser tabs ("Board · Acme Red Team"), the installed app's name, the sign-in page and exports. Empty: Castor.
- **Tagline** sits under the name on the sign-in page. Under [Single Sign-On](Single-Sign-On) there's also a sign-in message, shown over the buttons.
- **Show "Powered by Castor"** (on by default) adds a small line to the sign-in page and "(Castor)" after the name on exports, once the name or a logo is yours.

## Logos

SVG, PNG, WebP, JPEG or GIF, up to 512 KB, with a transparent background. The page shows each one on the background it's for.

| Logo | Where |
| --- | --- |
| **Square logo** | The top of the navigation rail, the browser tab's icon, the installed app's icon; the sign-in page when there's no wordmark |
| **Wordmark** (horizontal) | The sign-in page, exports |
| **…for dark themes** (optional, both) | Used instead under a dark theme, when the light one doesn't show on dark |

iPhone and iPad home-screen icons have to be pictures, not SVG: with an SVG square logo, they keep Castor's. The browser tab and installed app pick up a change within about 30 seconds.

The instance's logos are public, since the sign-in page needs them before anyone signs in. A client's logo is only for people who are signed in.

## Reports

Timeline exports (a project's Home → Export, HTML or PDF) carry your wordmark (or the square logo and name) at the top left, and the project's client's logo at the top right. **Footer line** goes at the foot of every page of a PDF (empty: the project and "Timeline"), for "Confidential: prepared for the client only" and the like. "Exported … from" names your company.

**Client logos** are set in the same section: a logo (and one for dark themes) for each client. Projects belong to a client in their settings.

## Over the API

`GET /api/branding` (public) gives the name, tagline and logo addresses; `PUT`/`DELETE /api/branding/logo/{mark|mark_dark|wordmark|wordmark_dark}` (admins, a file upload) change them. The words are instance settings (`brand_name`, `brand_tagline`, `report_footer`, `powered_by` on `PATCH /api/settings`). A client's logo: `PUT`/`DELETE /api/clients/{id}/logo?variant=light|dark`; clients list `logo_url` and `logo_dark_url`.
