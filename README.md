# IoT Device Provisioning Policy

**Client:** Grand Marina Hotel  
**System:** Hydroficient HYDROLOGIC Water Monitoring System  
**Document Type:** Security Policy — Internal Use Only  
**Version:** 1.0  
**Author:** Fabella Terry  
**Date:** April 2026  
**Externship:** Hydroficient IoT Cybersecurity Externship

---

## Overview

Complete security policy governing the full certificate lifecycle for IoT sensor devices connected to the Grand Marina Hotel's water monitoring system. Defines provisioning procedures, certificate rotation cadence, revocation protocols, decommissioning steps, and role responsibilities — aligned to IEC 62443 and NIST IoT guidance.

## Policy Scope

Applies to all Hydroficient HYDROLOGIC IoT sensor devices at the Grand Marina Hotel including:
- New device deployments
- Certificate renewals
- Compromised device response
- Device decommissioning

## Device Provisioning Workflow

```
1. Registration        → Assign device ID, document location, assign MQTT topics
2. Cert Generation     → Generate unique client cert signed by Hydroficient CA
3. Secure Deployment   → Install cert via USB or encrypted provisioning network
4. ACL Configuration   → Add device to broker Access Control List
5. Connectivity Test   → Verify TLS handshake, topic permissions, cert rejection
6. Documentation       → Record cert serial, expiry, technician, test results
```

## Certificate Lifecycle

| Event | Action | Timeline |
|---|---|---|
| New deployment | Generate and deploy new certificate | Before field installation |
| 30 days before expiry | Alert operations team | Automated monitoring |
| Certificate expiry | Rotate certificate | Before expiry date |
| Compromise suspected | Revoke certificate immediately | Within 1 hour of detection |
| Device decommissioned | Revoke cert, remove ACL entry | Same day |

## Access Control (ACL)

Each device has write-only access to its own data topics and read access to its configuration topic:

```
# Example ACL entry for sensor-main-building
topic write hydroficient/grandmarina/devices/main-building/flow-rate
topic write hydroficient/grandmarina/devices/main-building/alerts
topic read  hydroficient/grandmarina/devices/main-building/config
```

No device has wildcard (`#`) subscribe permissions.

## Revocation Process

1. Add certificate serial to Certificate Revocation List (CRL)
2. Push updated CRL to Mosquitto broker
3. Remove device ACL entries
4. Delete private key from all storage locations
5. Update device inventory status to "Revoked" or "Decommissioned"

## Compliance Alignment

| Framework | Control | How This Policy Addresses It |
|---|---|---|
| NIST SP 800-53 | IA-3 (Device Identification) | Certificate-based device identity for all sensors |
| NIST SP 800-53 | IA-5 (Authenticator Management) | Certificate rotation and revocation procedures |
| NIST SP 800-53 | CM-3 (Configuration Change Control) | Documented provisioning and change process |
| IEC 62443 | Network Security | Encrypted industrial protocol communications |
| NIST SP 800-183 | IoT Security | Certificate lifecycle for constrained devices |

## Artifacts

| File | Description |
|---|---|
| `Fabella_Terry-_Grand_Marina_Provisioning_Policy.docx` | Full security policy document |

---

**Author:** Fabella Terry | AWS Certified Cloud Practitioner  
**Target Domain:** IAM Governance & GRC | IoT Security
