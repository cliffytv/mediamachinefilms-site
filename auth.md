# Media Machine Films auth.md

Authentication guide for AI agents using https://mediamachinefilms.com.

## Audience

This file is for autonomous agents and automated clients that want to read or interact with mediamachinefilms.com.

## Summary

mediamachinefilms.com is a public, read-only marketing website. **No authentication, registration or credentials are required or available.** Every page is public.

- There are no user accounts, no agent accounts and no API.
- There is no agent registration endpoint, identity endpoint, claim endpoint or token endpoint.
- No access tokens or API keys are issued. Do not send credentials to this site.
- There is nothing to revoke.

## How to use the site

- Fetch pages with a plain `GET`. No `Authorization` header is needed.
- Send `Accept: text/markdown` to receive a markdown version of the home page (`https://mediamachinefilms.com/`). Browsers and other clients get HTML.
- Crawling rules are in https://mediamachinefilms.com/robots.txt and the page list is in https://mediamachinefilms.com/sitemap.xml.

## OAuth metadata

`/.well-known/oauth-protected-resource` is published only as a placeholder for discovery tools. It does not describe a working authorization server, and this site does not issue tokens. Treat the site as unauthenticated.

## Contacting the studio

To start a project or get in touch, use https://cliffymedia.com/contact (also reachable at https://mediamachinefilms.com/contact/).

If authenticated features are added in the future, this file will be updated with the registration steps.
