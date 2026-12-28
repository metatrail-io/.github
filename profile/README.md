<img src="https://raw.githubusercontent.com/metatrail-io/.github/main/profile/metatrail-avatar.png" alt="Metatrail" width="96" align="right">

# Metatrail

**See what any website is built with.** Metatrail scans the web and keeps a record for each site: its
technology, each host of the company, its DNS and mail records, its certificates, and what changed since 2021.

- **Look up a site**: <https://app.metatrail.io>
- **Find sites by technology**: <https://metatrail.io/vendors>
- **API**: one GraphQL endpoint, in each plan and in the free plan. [Documentation](https://metatrail.io/docs)
- **Signup fraud check**: send the email domain of a new customer and get `allow`, `review` or `block`, with
  the reasons. [Guide](https://metatrail.io/docs/fraud-prevention)

## Repositories

| Repository | What it is |
| --- | --- |
| [nextjs-signup-guard](https://github.com/metatrail-io/nextjs-signup-guard) | A signup form in Next.js that stops throwaway email addresses with one API call. About 100 lines. |
| [signup-guards](https://github.com/metatrail-io/signup-guards) | The same check as a signup hook for Auth0, Supabase, Clerk, Firebase and Auth.js. No dependency. |

## Start

A free account has an API key and 50 calls a day, with no card: <https://app.metatrail.io/signup>

```sh
curl https://api.metatrail.io/api/v1/trust \
  -H "Authorization: Bearer $METATRAIL_KEY" \
  -H "Content-Type: application/json" \
  -d '{"domain": "mailinator.com"}'
```

## Links

- [Blog](https://metatrail.io/blog) and [changelog](https://app.metatrail.io/changelog.md)
- [For AI agents](https://metatrail.io/docs/ai-agents): `llms.txt` and `AGENTS.md`
- [Our crawler](https://metatrail.io/bot): what MetatrailBot is, its addresses, and how to block it
- [Contact](https://app.metatrail.io/contact)
