# Overview

> ## Connection

> ## Routing

---
# 824i

---
# 850i

---
# 862i

---
# 810o

---
# 856o
**Rule: MEA Segment – Shipment Weight**

**Business Context**

Shipment weight is not available when the ASN is generated. Partner requested a hardcoded value to satisfy validation.

| Field | Value |
|---|---|
| Rule ID | TP-A.856o.MEA |
| Description | Hardcode MEA segment due to missing shipment weight |
| Trading Partner | TP-A |
| Partner Codes | TP-X, TP-P, TP-D |
| Document Type | 856 Outbound |
| Segment | MEA |

**Implementation**

| Element | Value |
|---|---|
| MEA Segment | Hardcoded |
| Weight | `1` |

---
**Rule: TD5 Segment – Routing**

**Business Context**

Partner requires a routing qualifier while allowing the actual route code to be sourced dynamically.

| Field | Value |
|---|---|
| Rule ID | TP-A.856o.TD5 |
| Description | Populate routing information with mixed static and dynamic values |
| Trading Partner | TP-A |
| Partner Codes | TP-X, TP-P, TP-D |
| Document Type | 856 Outbound |
| Segment | TD5 |

**Implementation**

| Element | Value |
|---|---|
| TD5-01 | Hardcoded `2` |
| TD5-03 | Source routing code |

---

