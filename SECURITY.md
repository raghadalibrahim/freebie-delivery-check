# Security policy

## Access

Keep this form internal. Grant execution access only to trusted operators. Use a dedicated test inbox and fictional signup details. Store OAuth credentials in n8n and grant only the permissions needed to search and read test mail.

## Network boundaries

Only check pages you own or have permission to test. The workflow follows redirects. URL validation alone cannot control where a hostname resolves or where a redirect leads. Restrict outbound requests at the network level to approved destinations and block access to private services. Never attach Gmail credentials to the three page checks.

## Privacy

The workflow reads a matching email and processes its headers and body. Avoid personal inboxes, private download tokens and real subscriber data. Review execution retention settings and remove addresses, access tokens and private links from screenshots before sharing.

Report issues privately to the repository owner with redacted reproduction steps. Revoke exposed credentials promptly.
