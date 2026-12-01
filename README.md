# SOC Home Lab – Hands-on Implementation

A practical home-lab project documenting endpoint monitoring and security-event visibility with **Wazuh**.

> **Scope note:** This repository documents only the components visible in the current lab evidence. It does not claim that every Wazuh capability or attack simulation has been implemented.

## Lab environment

| Component | Evidence |
|---|---|
| Wazuh dashboard / manager | Dashboard accessed through the local lab network |
| Windows endpoint | Windows 10 Pro, agent ID `001`, agent version `v4.14.10` |
| Linux endpoint | Ubuntu 24.04 LTS, agent ID `002`, agent version `v4.14.10` |
| Agent status | 2 active agents shown in the Endpoints view |

## Work demonstrated

- **Endpoint monitoring:** The Endpoints page shows two active agents, one Windows and one Ubuntu.
- **Security overview:** The dashboard displays alert counts by severity for the selected 24-hour period: 11 critical, 183 high, 2,660 medium and 553 low.
- **Event discovery:** The Discover view shows 3,407 hits for the selected period and includes Windows endpoint event fields.
- **Rule management:** The Rules page displays 4,516 Wazuh rules.

These figures are observations from the captured dashboard at the time shown in the screenshots. They are not a measure of unique incidents or proof that all alerts were malicious.

## Evidence

Screenshots will be stored in [evidence/wazuh](evidence/wazuh/). Each image should be an original capture from this lab and should be accompanied by a short explanation.

## Repository structure

```text
.
├── README.md
├── REFERENCES.md
└── evidence/
    └── wazuh/
        └── README.md
```

## Learning outcomes

- Viewing enrolled endpoint agents and their status
- Reviewing security alerts grouped by severity
- Exploring collected endpoint events in Discover
- Navigating Wazuh's detection-rule catalogue

## Safety and privacy

Before publishing screenshots or configuration files, remove passwords, API keys, tokens, public IP addresses and other sensitive information. The screenshots may contain private lab-network addresses; mask them if you do not want those details public.

## Disclaimer

This is an educational home lab for cybersecurity learning. Wazuh alert counts and rule availability are presented as observed dashboard data, not as proof of a production SOC deployment.
