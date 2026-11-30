# GetSite documentation

Source for [docs.getsite.ai](https://docs.getsite.ai), built with [Mintlify](https://mintlify.com).

## Layout

| Path | Content |
| --- | --- |
| `index.mdx`, `faq.mdx` | Overview and FAQ |
| `build/` | Creating a site, the editor, pages, publishing, site settings |
| `features/` | Domains, mailboxes, forms, analytics, A/B tests, CMS, payments, campaigns, leads, tools, automations |
| `developers/` | REST API and MCP server |
| `account/` | Account and billing |
| `pricing/` | Plans, features by plan, credit costs |
| `changelog/` | Versioned release notes up to 2.0.0 (no longer maintained) |
| `docs.json` | Navigation and theme |

## Preview locally

```sh
npx mintlify dev
```

## Publishing

Pushing to `main` deploys through the Mintlify GitHub app.

## Source of truth

Plan limits, feature gates and credit costs come from `apps/common/src/lib/consts.ts` in the `getsite` monorepo. Check it before changing a number here.
