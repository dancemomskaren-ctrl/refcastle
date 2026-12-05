# Atelier Library

A private creative-reference companion for personal design research.

**Status:** Proposed integration; Pinterest authorization and implementation are pending. This page describes the intended initial release, not a currently working service.

## Intended functionality

- Connect the account holder's Pinterest account through official OAuth authorization.
- Retrieve authorized non-secret boards and saved pins on demand using read-only API permissions (`boards:read`, `pins:read`).
- View and locally organize references for design projects while preserving attribution and links to the original Pinterest pins.
- Support local AI-assisted organization only where permitted, without training models, exporting Pinterest API data or sending it to hosted AI services.

The initial design uses ephemeral session data rather than a persistent Pinterest archive. It does not automate posting, modify pins or boards, scrape Pinterest, or collect passwords. Access can be revoked through Pinterest account settings.

This is a separate proposed companion project documented within the RefCastle repository; it does not change the existing RefCastle application.

[Privacy policy](PRIVACY.md) · [Project contact](https://github.com/dancemomskaren-ctrl/refcastle/issues)

Independent project. Not affiliated with or endorsed by Pinterest.
