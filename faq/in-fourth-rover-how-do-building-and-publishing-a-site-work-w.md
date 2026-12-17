---
question: >-
  In Fourth Rover, how do building and publishing a site work, what can preview
  show, and which roles can publish? What should I check if the live site
  appears stale?
status: draft
---
## Answer

**Build preview** rebuilds a preview and can include drafts; it does not update the production site. **Publish site** is a separate, Admin-only action that publishes production using published entries. The handbook does not describe a rollback procedure or specify whether a particular preview URL is public or access-controlled, so confirm preview access with the site operator before sharing a link.

Trusted members can build previews; Admins can publish. The handbook’s cited section does not establish which other editing actions a colleague can access.

The documented Cloudflare setup uses a cache plugin that empties the zone after each production build, but that does not confirm the plugin is enabled on a particular site. The handbook does not prescribe domain-specific proxy or SSL/TLS settings. If the live site is stale or broken, compare the preview and live addresses, latest build time, and errors; verify the live URL while signed out. If it remains stale after a current build, compare the route, build output, and cache with the site operator.

**Sources:** [Studio](/docs/studio), “Site”; [brain.yaml Reference](/docs/brain-yaml-reference), “http”; [Troubleshooting](/docs/troubleshooting), “Publish site: why isn’t my post live?” and “Git has the change but the site still shows old text.”

## Sources

- [Troubleshooting](https://docs.rizom.ai/docs/troubleshooting "doc:troubleshooting")
- [brain.yaml Reference](https://docs.rizom.ai/docs/brain-yaml-reference "doc:brain-yaml-reference")
- [Studio](https://docs.rizom.ai/docs/studio "doc:studio")
