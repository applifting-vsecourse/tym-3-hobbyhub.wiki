[Doménový model](Domenovy-model) › **Skupiny** · balíček `groups` · 3 prvků

Balíčky: [Akce](Model-Akce) · [Uživatelé](Model-Uzivatele) · **Skupiny** · [Moderace](Model-Moderace) · [Abstraktní předci](Model-Abstraktni-predci) · [Datové typy](Model-Datove-typy) · [Výčty](Model-Vycty)

## Diagram

[![Diagram tříd Skupiny](images/domenovy-model/Group.png)](images/domenovy-model/Group.png)

*Kliknutím na obrázek ho otevřete v plné velikosti.*

**Obsah:** [Group](#group) · [GroupMembership](#groupmembership) · [MembershipRequest](#membershiprequest)

---

## Group

třída v balíčku `groups` · diagram [Skupiny](#diagram)

**Atributy**

| Atribut | Typ | Násobnost | Poznámka |
|---|---|---|---|
| `+name` | `string` | `1` |  |
| `+description` | `string` | `1` |  |
| `+tags` | `string` | `*` |  |
| `+location` | [Location](Model-Datove-typy#location) | `0..1` |  |
| `+usualSchedule` | `string` | `0..1` |  |
| `+visibility` | [GroupVisibility](Model-Vycty#groupvisibility) | `1` |  |
| `+approvalMode` | [ApprovalMode](Model-Vycty#approvalmode) | `1` |  |
| `+applicationQuestion` | `string` | `0..1` |  |
| `+isAnswerRequired` | `boolean` | `1` |  |
| `+inviteToken` | `string` | `0..1` |  |
| `+status` | [GroupStatus](Model-Vycty#groupstatus) | `1` |  |
| `+createdAt` | [datetime](Model-Datove-typy#datetime) | `1` |  |
| `+isHidden` | `boolean` | `1` |  |
| `+/memberCount` | `integer` | `1` | *odvozený*: `počet memberships` |
| `+/eventCount` | `integer` | `1` | *odvozený*: `počet akcí skupiny` |
| `+/averageRating` | [decimal](Model-Datove-typy#decimal) | `0..1` | *odvozený*: `průměr ze všech EventReview akcí skupiny` |

**Vazby**

| Role | Cílová třída | Násobnost | Druhý konec | Druh |
|---|---|---|---|---|
| `+activity` | [Activity](Model-Akce#activity) | `1` | `*` | asociace |
| `+events` | [Event](Model-Akce#event) | `*` | `0..1` (group) | asociace |
| `+memberships` | [GroupMembership](#groupmembership) | `*` | `1` | **kompozice** |
| `+membershipRequests` | [MembershipRequest](#membershiprequest) | `*` | `1` | **kompozice** |

**Operace**

- `+ regenerateInviteToken()`
- `+ invalidateInviteToken()`
- `+ joinByInvite(user: User): GroupMembership`
- `+ removeMember(user: User)`
- `+ transferOwnership(newOwner: User)`
- `+ promoteToAdmin(user: User)`
- `+ demoteAdmin(user: User)`
- `+ cancel(cancelFutureEvents: boolean)`

<a id="omezeni-group"></a>**Omezení**

- *celá třída*: `skupina má právě jednoho člena s role == OWNER`
- *celá třída*: `isAnswerRequired ⇒ applicationQuestion je vyplněna`
- *celá třída*: `visibility == PRIVATE ⇒ skupina se nezobrazuje veřejně a nejde o ni žádat`
- *celá třída*: `status == CANCELLED ⇒ nové akce ani členství nevznikají`

**Odkazují sem:** [Event](Model-Akce#event).group

---

## GroupMembership

třída v balíčku `groups` · diagram [Skupiny](#diagram)

**Atributy**

| Atribut | Typ | Násobnost | Poznámka |
|---|---|---|---|
| `+role` | [GroupRole](Model-Vycty#grouprole) | `1` |  |
| `+joinedAt` | [datetime](Model-Datove-typy#datetime) | `1` |  |

**Vazby**

| Role | Cílová třída | Násobnost | Druhý konec | Druh |
|---|---|---|---|---|
| `+user` | [User](Model-Uzivatele#user) | `1` | `*` | asociace |

<a id="omezeni-groupmembership"></a>**Omezení**

- *celá třída*: `OWNER nemůže opustit skupinu, dokud nepředá správu`
- *celá třída*: `uživatel je ve skupině nejvýš jednou`

**Odkazují sem:** [Group](#group).memberships

---

## MembershipRequest

třída v balíčku `groups` · dědí z [Request](Model-Abstraktni-predci#request) · diagram [Skupiny](#diagram)

**Vazby**

| Role | Cílová třída | Násobnost | Druhý konec | Druh |
|---|---|---|---|---|
| `+user` | [User](Model-Uzivatele#user) | `1` | `*` | asociace |

<a id="omezeni-membershiprequest"></a>**Omezení**

- *celá třída*: `uživatel má u skupiny nejvýš jednu žádost ve stavu PENDING`
- *celá třída*: `žadatel ještě není členem skupiny`
- *celá třída*: `status == APPROVED ⇒ žadatel je členem skupiny`
- *celá třída*: `isAnswerRequired ∧ applicationQuestion je vyplněna ⇒ message je vyplněna`
- *celá třída*: `žadatel není blokován držitelem role OWNER ani ADMIN skupiny`
- *celá třída*: `žadatel má ověřený e-mail`

**Odkazují sem:** [Group](#group).membershipRequests
