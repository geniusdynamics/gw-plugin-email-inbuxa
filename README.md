# Inbuxa mail for Gen Workspace

**Status: planned.** This repository is an MIT-licensed project skeleton for [Gen Workspace](https://github.com/geniusdynamics/gen-workspace). It does not contain an installable plugin or a working mail integration and is not listed in the [Gen Workspace Extensions catalog](https://github.com/geniusdynamics/gen-workspace-extensions#excluded-entries).

The planned adapter will let the Gen Workspace Mail app use Inbuxa as the authoritative mailbox service through JMAP ([RFC 8620](https://www.rfc-editor.org/rfc/rfc8620) and [RFC 8621](https://www.rfc-editor.org/rfc/rfc8621)). In external mode, mailbox changes will update a tenant- and account-scoped Drizzle read model; writes and attachment blobs will stay with Inbuxa. Saving an attachment to Gen Drive will be an explicit, separately authorized copy. Tenant provisioning selects `PROVIDER_MAIL=inbuxa`; native mail remains a separate option.

## Plugin identity

The current Workspace resolver maps the repository key `geniusdynamics/gw-plugin-email-inbuxa` to the future `mailflare.id` `gw-plugin-email-inbuxa`. `inbuxa` is the separate provider-policy value, not the manifest ID.

For a future implementation, use the private, host-provided `@genius/workspace-plugin-sdk` with a Gen Workspace checkout that supports it. Older hosts may expose only `@mailflare/plugin-sdk`.

The Workspace SDK's `./mail` export contract covers mail transport, intake, and domain provider setup. It does not define the authenticated mailbox and synchronization interface needed here. That host integration and its SDK compatibility must be verified before a release declares a manifest or connector export.

## Interoperability boundary

Use the shared Genius ID (Zitadel) public OIDC issuer `https://id.${ROOT_DOMAIN}` and the `GENIUSID_*` contract. Bind JMAP discovery, endpoint allowlists, and mailbox access to the verified active `org_id`, subject, authorized account, and access-token audience. Validate the JMAP session's capabilities before using extensions such as JMAP Sieve.

Connect to separate, unmodified Inbuxa services over supported standards only. CalDAV and CardDAV for the calendar and contacts apps remain separate from this mail adapter. Administration that lacks a standard interface belongs in the separate Inbuxa admin application. The adapter will be independently implemented from public standards with original test fixtures; it does not reuse Inbuxa's AGPL source, assets, templates, or fixtures.

See [Architecture Decisions §§3–5 and 7.1](https://github.com/geniusdynamics/gen-workspace/blob/main/ARCHITECTURE-DECISIONS.md#71-email) for the host integration contract.

## License

[MIT](LICENSE) © 2026 Genius Dynamics.
