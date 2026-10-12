[Doménový model](Domenovy-model) › **Moderace** · balíček `moderation` · 5 prvků

Balíčky: [Akce](Model-Akce) · [Uživatelé](Model-Uzivatele) · [Skupiny](Model-Skupiny) · **Moderace** · [Abstraktní předci](Model-Abstraktni-predci) · [Datové typy](Model-Datove-typy) · [Výčty](Model-Vycty)

## Diagram

[![Diagram tříd Moderace](images/domenovy-model/Moderation.png)](images/domenovy-model/Moderation.png)

*Kliknutím na obrázek ho otevřete v plné velikosti.*

**Obsah:** [Administrator](#administrator) · [AuditLogEntry](#auditlogentry) · [DataRequest](#datarequest) · [Report](#report) · [ReportReason](#reportreason)

---

## Administrator

třída v balíčku `moderation` · diagram [Moderace](#diagram)

**Atributy**

| Atribut | Typ | Násobnost | Poznámka |
|---|---|---|---|
| `+name` | `string` | `1` |  |
| `+email` | `string` | `1` |  |
| `+createdAt` | [datetime](Model-Datove-typy#datetime) | `1` |  |

**Odkazují sem:** [Report](#report).assignee, [AuditLogEntry](#auditlogentry).admin, [DataRequest](#datarequest).resolvedBy

---

## AuditLogEntry

třída v balíčku `moderation` · diagram [Moderace](#diagram)

**Atributy**

| Atribut | Typ | Násobnost | Poznámka |
|---|---|---|---|
| `+createdAt` | [datetime](Model-Datove-typy#datetime) | `1` |  |
| `+action` | `string` | `1` |  |
| `+targetType` | `string` | `1` |  |
| `+targetId` | `string` | `1` |  |
| `+description` | `string` | `0..1` |  |

**Vazby**

| Role | Cílová třída | Násobnost | Druhý konec | Druh |
|---|---|---|---|---|
| `+admin` | [Administrator](#administrator) | `1` | — | asociace |

---

## DataRequest

třída v balíčku `moderation` · diagram [Moderace](#diagram)

**Atributy**

| Atribut | Typ | Násobnost | Poznámka |
|---|---|---|---|
| `+type` | [DataRequestType](Model-Vycty#datarequesttype) | `1` |  |
| `+requestedAt` | [datetime](Model-Datove-typy#datetime) | `1` |  |
| `+resolvedAt` | [datetime](Model-Datove-typy#datetime) | `0..1` |  |

**Vazby**

| Role | Cílová třída | Násobnost | Druhý konec | Druh |
|---|---|---|---|---|
| `+user` | [User](Model-Uzivatele#user) | `1` | `*` | asociace |
| `+resolvedBy` | [Administrator](#administrator) | `0..1` | `*` | asociace |

<a id="omezeni-datarequest"></a>**Omezení**

- *celá třída*: `resolvedAt je vyplněn ⇔ resolvedBy je vyplněn`

---

## Report

třída v balíčku `moderation` · diagram [Moderace](#diagram)

**Atributy**

| Atribut | Typ | Násobnost | Poznámka |
|---|---|---|---|
| `+text` | `string` | `0..1` |  |
| `+createdAt` | [datetime](Model-Datove-typy#datetime) | `1` |  |
| `+status` | [ReportStatus](Model-Vycty#reportstatus) | `1` |  |
| `+resolutionNote` | `string` | `0..1` |  |
| `+resolvedAt` | [datetime](Model-Datove-typy#datetime) | `0..1` |  |

**Vazby**

| Role | Cílová třída | Násobnost | Druhý konec | Druh |
|---|---|---|---|---|
| `+reporter` | [User](Model-Uzivatele#user) | `1` | `*` | asociace |
| `+assignee` | [Administrator](#administrator) | `0..1` | `*` | asociace |
| `+targetEvent` | [Event](Model-Akce#event) | `0..1` | — | asociace |
| `+targetUser` | [User](Model-Uzivatele#user) | `0..1` | — | asociace |
| `+reason` | [ReportReason](#reportreason) | `1` | `*` | asociace |

<a id="omezeni-report"></a>**Omezení**

- *celá třída*: `právě jeden z targetEvent, targetUser je vyplněn`
- *celá třída*: `reporter ≠ targetUser`
- *celá třída*: `status = RESOLVED ⇔ resolvedAt je vyplněn`

---

## ReportReason

třída v balíčku `moderation` · diagram [Moderace](#diagram)

**Atributy**

| Atribut | Typ | Násobnost | Poznámka |
|---|---|---|---|
| `+name` | `string` | `1` |  |

**Odkazují sem:** [Report](#report).reason
