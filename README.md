# Cisco Meraki Group Policy & Traffic Shaping

[Meraki 01 · Client VPN](https://github.com/AldrinRivaldo/cisco-meraki-client-vpn)  /  **Meraki 02 · Guest access**

I configured a guest group policy to limit bandwidth in both directions and restrict access to selected internal destinations. I then reviewed the policy assignment in the Guest VLAN preview.

| Download limit | Upload limit | Layer 3 rules | VLAN assignment |
|---:|---:|---|---|
| 71,680 Kb/s | 71,680 Kb/s | 4 deny rules, then default allow | Preview captured |

## 01 · Bandwidth and access rules

[![Meraki policy editor showing matching upload and download limits and four Layer 3 deny rules](evidence/01-policy.png)](evidence/01-policy.png)

The four rules cover any protocol and port for their respective destinations. The default rule allows remaining traffic at this policy layer. A new internal destination outside those entries would need a separate review.

The screenshot shows a custom bandwidth limit. It does not establish measured throughput or application-specific prioritization.

## 02 · Guest VLAN assignment

[![Add VLAN preview with a group policy selected for the Guest VLAN](evidence/02-vlan-preview.png)](evidence/02-vlan-preview.png)

The preview shows the selected policy on the Guest IPv4 row. The capture ends before the update is confirmed.

## How I would verify enforcement

| Check | Evidence to collect after deployment |
|---|---|
| Policy assignment | Confirm the effective policy on a guest test device and check for overrides. |
| Restricted traffic | Compare an approved test service inside a restricted range with an allowed control. Correlate the result with firewall events where available. |
| Bandwidth | Test upload and download separately against a controlled endpoint. Compare repeated runs with an unrestricted baseline on the same access link. |

These checks are a follow-up plan. The screenshots document configuration and review only.

*The screenshots omit site details, policy names, internal addresses, VLAN ID and rule comments. Dark bars replace the original pixels.*
