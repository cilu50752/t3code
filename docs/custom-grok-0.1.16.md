# Custom Grok CLI restore (0.1.16 Nightly)

Base: v0.1.16-nightly.20261211.6042 (82d0ef70f0d573d09a022922cf5755ead0723acb).
Driver source: upstream before PR #46363, commit 390b7ee49dd61c6d08f77e500bca3ee463a33116.

Grok CLI uses driver ID `grok`; the SDK integration retains `cursor`. Enable Grok CLI in Settings > Providers and configure the local grok executable. Existing CLI credentials are retained. Usage reads still require permission. The current shared ACP adapter and MCP gateway are not reverted. Native HTTP MCP depends on the CLI's advertised transport; OAuth-routed servers use the upstream stdio bridge when applicable. Importing old Grok MCP configuration automatically is not included.

The custom Windows workflow typechecks the integration, runs restored Grok tests and shared MCP tests, and builds an unsigned x64 installer with SHA-256 checksums. A real Grok CLI subscription is not available in CI; live authentication, actual tool invocation and session recovery require local verification. Back up existing T3 data before testing the Nightly build.
