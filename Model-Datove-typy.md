[Doménový model](Domenovy-model) › **Datové typy** · balíček `_DataTypes` · 4 prvků

Balíčky: [Akce](Model-Akce) · [Uživatelé](Model-Uzivatele) · [Skupiny](Model-Skupiny) · [Moderace](Model-Moderace) · [Abstraktní předci](Model-Abstraktni-predci) · **Datové typy** · [Výčty](Model-Vycty)

**Obsah:** [Location](#location) · [ParticipantStats](#participantstats) · [datetime](#datetime) · [decimal](#decimal)

---

## Location

`«datatype»` · datový typ v balíčku `_DataTypes` · diagram [Akce](Model-Akce#diagram), [Uživatel](Model-Uzivatele#diagram)

**Atributy**

| Atribut | Typ | Násobnost | Poznámka |
|---|---|---|---|
| `+city` | `string` | `1` | jen pro čtení |
| `+country` | `string` | `1` | jen pro čtení |
| `+district` | `string` | `0..1` |  |
| `+latitude` | [decimal](#decimal) | `1` | jen pro čtení |
| `+longitude` | [decimal](#decimal) | `1` | jen pro čtení |
| `+placeName` | `string` | `0..1` | jen pro čtení |
| `+postalCode` | `string` | `1` | jen pro čtení |
| `+street` | `string` | `1` | jen pro čtení |

**Použito jako typ:** [Event](Model-Akce#event).location, [User](Model-Uzivatele#user).homeLocation, [User](Model-Uzivatele#user).temporaryLocation, [Group](Model-Skupiny#group).location

---

## ParticipantStats

`«datatype»` · datový typ v balíčku `_DataTypes` · diagram [Akce](Model-Akce#diagram)

**Atributy**

| Atribut | Typ | Násobnost | Poznámka |
|---|---|---|---|
| `+medianAge` | `integer` | `1` |  |
| `+maleShare` | [decimal](#decimal) | `1` |  |
| `+femaleShare` | [decimal](#decimal) | `1` |  |
| `+includedCount` | `integer` | `1` |  |
| `+occupiedCount` | `integer` | `1` |  |

---

## datetime

`«primitive»` · primitivní typ v balíčku `_DataTypes`

**Použito jako typ:** [Event](Model-Akce#event).cancelledAt, [Event](Model-Akce#event).createdAt, [Event](Model-Akce#event).endAt, [Event](Model-Akce#event).publishedAt, [Event](Model-Akce#event).startAt, [Event](Model-Akce#event).updatedAt, [Participation](Model-Akce#participation).offerExpiresAt, [Participation](Model-Akce#participation).confirmedAt, [Participation](Model-Akce#participation).cancelledAt, [BoardPost](Model-Akce#boardpost).createdAt, [BoardPost](Model-Akce#boardpost).updatedAt, [Promotion](Model-Akce#promotion).startsAt, [Promotion](Model-Akce#promotion).endsAt, [Review](Model-Akce#review).createdAt, [User](Model-Uzivatele#user).emailVerifiedAt, [User](Model-Uzivatele#user).phoneVerifiedAt, [User](Model-Uzivatele#user).registeredAt, [User](Model-Uzivatele#user).temporaryLocationValidUntil, [User](Model-Uzivatele#user).termsAcceptedAt, [User](Model-Uzivatele#user).onboardingCompletedAt, [PackagePurchase](Model-Uzivatele#packagepurchase).purchasedAt, [GroupMembership](Model-Skupiny#groupmembership).joinedAt, [Group](Model-Skupiny#group).createdAt, [Request](Model-Abstraktni-predci#request).requestedAt, [Request](Model-Abstraktni-predci#request).decidedAt, [Administrator](Model-Moderace#administrator).createdAt, [Report](Model-Moderace#report).createdAt, [Report](Model-Moderace#report).resolvedAt, [AuditLogEntry](Model-Moderace#auditlogentry).createdAt, [DataRequest](Model-Moderace#datarequest).requestedAt, [DataRequest](Model-Moderace#datarequest).resolvedAt

---

## decimal

`«primitive»` · primitivní typ v balíčku `_DataTypes`

**Použito jako typ:** [Event](Model-Akce#event).averageRating, [Event](Model-Akce#event).contributionAmount, [Location](#location).latitude, [Location](#location).longitude, [ParticipantStats](#participantstats).maleShare, [ParticipantStats](#participantstats).femaleShare, [User](Model-Uzivatele#user).organizerRating, [User](Model-Uzivatele#user).organizerReliabilityScore, [User](Model-Uzivatele#user).participantRating, [User](Model-Uzivatele#user).reliabilityScore, [PromotionPackage](Model-Uzivatele#promotionpackage).price, [PackagePurchase](Model-Uzivatele#packagepurchase).pricePaid, [Group](Model-Skupiny#group).averageRating
