# Wazuh Dashboard Evidence

Add the original screenshots from the lab here. The images should be genuine captures from the user's environment, not recreated or taken from a tutorial.

Recommended filenames:

1. `01-endpoint-agents.webp` — Endpoints view showing two active agents: Windows 10 Pro (ID 001) and Ubuntu 24.04 LTS (ID 002).
2. `02-wazuh-overview.webp` — Overview page showing alert severity counts for the selected 24-hour period.
3. `03-log-discovery.webp` — Discover page showing collected events and Windows endpoint telemetry.
4. `04-detection-rules.webp` — Rules page showing the Wazuh rule catalogue.

## Evidence notes

- The overview screenshot shows 11 critical, 183 high, 2,660 medium and 553 low alerts for the displayed period.
- The Discover screenshot shows 3,407 hits for its selected period.
- These are dashboard observations, not a count of confirmed unique incidents or proof that all events are malicious.

Before committing, check images for credentials, tokens, public IP addresses and other private information. Mask internal network details if you do not want them publicly visible.
