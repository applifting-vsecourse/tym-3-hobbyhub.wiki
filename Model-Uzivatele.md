[Doménový model](Domenovy-model) › **Uživatelé** · balíček `users` · 4 prvků

Balíčky: [Akce](Model-Akce) · **Uživatelé** · [Skupiny](Model-Skupiny) · [Moderace](Model-Moderace) · [Abstraktní předci](Model-Abstraktni-predci) · [Datové typy](Model-Datove-typy) · [Výčty](Model-Vycty)

## Diagram

[![Diagram tříd Uživatel](images/domenovy-model/User.png)](images/domenovy-model/User.png)

*Kliknutím na obrázek ho otevřete v plné velikosti.*

**Obsah:** [PackagePurchase](#packagepurchase) · [PromotionPackage](#promotionpackage) · [User](#user) · [UserInterest](#userinterest)

---

## PackagePurchase

třída v balíčku `users` · diagram [Uživatel](#diagram)

**Atributy**

| Atribut | Typ | Násobnost | Poznámka |
|---|---|---|---|
| `+purchasedAt` | [datetime](Model-Datove-typy#datetime) | `1` |  |
| `+pricePaid` | [decimal](Model-Datove-typy#decimal) | `1` |  |
| `+/remainingPromotions` | `integer` | `1` | *odvozený*: `package.promotionCount - počet topování z tohoto nákupu` |

**Vazby**

| Role | Cílová třída | Násobnost | Druhý konec | Druh |
|---|---|---|---|---|
| `+package` | [PromotionPackage](#promotionpackage) | `1` | `*` | asociace |

<a id="omezeni-packagepurchase"></a>**Omezení**

- *celá třída*: `/remainingPromotions >= 0`

**Odkazují sem:** [Promotion](Model-Akce#promotion).purchase, [User](#user).purchases

---

## PromotionPackage

třída v balíčku `users` · diagram [Uživatel](#diagram)

**Atributy**

| Atribut | Typ | Násobnost | Poznámka |
|---|---|---|---|
| `+name` | `string` | `1` |  |
| `+promotionCount` | `integer` | `1` |  |
| `+price` | [decimal](Model-Datove-typy#decimal) | `1` |  |
| `+isActive` | `boolean` | `1` |  |

**Odkazují sem:** [PackagePurchase](#packagepurchase).package

---

## User

třída v balíčku `users` · diagram [Akce](Model-Akce#diagram), [Skupiny](Model-Skupiny#diagram), [Uživatel](#diagram), [Moderace](Model-Moderace#diagram)

**Atributy**

| Atribut | Typ | Násobnost | Poznámka |
|---|---|---|---|
| `+/age` | `integer` | `1` | *odvozený*: `výpočet z birthDate k dnešnímu datu, jen pro kontrolu 18+ a statistiky` |
| `+/attendedEventsCount` | `integer` | `1` | *odvozený*: `počet účastí ve stavu ATTENDED` |
| `+bio` | `string` | `0..1` |  |
| `+birthDate` | `date` | `1` | [1× omezení](#omezeni-user) |
| `+disabledNotifications` | [NotificationType](Model-Vycty#notificationtype) | `*` |  |
| `+displayName` | `string` | `1` | nickname, a když chybí, tak firstName |
| `+email` | `string` | `1` | [1× omezení](#omezeni-user) |
| `+emailVerifiedAt` | [datetime](Model-Datove-typy#datetime) | `0..1` |  |
| `+/freePromotionsLeft` | `integer` | `1` | *odvozený*: `3 - počet Promotion se source == FREE_MONTHLY v aktuálním měsíci` |
| `+gender` | [Gender](Model-Vycty#gender) | `1` |  |
| `+authId` | `string` | `1` |  |
| `-homeLocation` | [Location](Model-Datove-typy#location) | `0..1` |  |
| `+/isEmailVerified` | `boolean` | `1` | *odvozený*: `emailVerifiedAt je vyplněn` |
| `+/organizerRating` | [decimal](Model-Datove-typy#decimal) | `0..1` | *odvozený*: `průměr ze všech EventReview uživ. akcí` |
| `+/organizerReliabilityScore` | [decimal](Model-Datove-typy#decimal) | `1` | *odvozený*: `z akcí CANCELLED po storno lhůtě a NOT_HELD` |
| `+/participantRating` | [decimal](Model-Datove-typy#decimal) | `0..1` | *odvozený*: `průměr ParticipantReview.stars, kde je hodnoceným` |
| `+phone` | `string` | `0..1` | F-03.3 (Nice to have) |
| `+phoneVerifiedAt` | [datetime](Model-Datove-typy#datetime) | `0..1` |  |
| `+photoUrl` | `string` | `0..1` |  |
| `+preferredLanguage` | [Language](Model-Vycty#language) | `1` | výchozí `CS` |
| `+prefersOnlineEvents` | `boolean` | `1` |  |
| `+/profileCompleteness` | `integer` | `1` | *odvozený*: `procento vyplněných údajů z onboardingu (0-100)` |
| `+registeredAt` | [datetime](Model-Datove-typy#datetime) | `1` |  |
| `+/reliabilityScore` | [decimal](Model-Datove-typy#decimal) | `1` | *odvozený*: `z docházky, pozdních odhlášení a hodnocení organizátorem` |
| `+status` | [UserStatus](Model-Vycty#userstatus) | `1` |  |
| `+temporaryLocation` | [Location](Model-Datove-typy#location) | `0..1` |  |
| `+temporaryLocationValidUntil` | [datetime](Model-Datove-typy#datetime) | `0..1` |  |
| `+termsAcceptedAt` | [datetime](Model-Datove-typy#datetime) | `1` |  |
| `+travelRadiusKm` | `integer` | `0..1` |  |
| `+onboardingCompletedAt` | [datetime](Model-Datove-typy#datetime) | `0..1` |  |
| `+termsVersion` | `string` | `1` |  |

**Vazby**

| Role | Cílová třída | Násobnost | Druhý konec | Druh |
|---|---|---|---|---|
| `+interests` | [UserInterest](#userinterest) | `*` | `1` | **kompozice** |
| `+blockedUsers` | [User](#user) | `*` | `*` | asociace<br>[1× omezení](#omezeni-user) |
| `+purchases` | [PackagePurchase](#packagepurchase) | `*` | `1` | **kompozice** |

**Operace**

- `+ verifyEmail()`
- `+ completeOnboarding()`
- `+ block(user: User)`
- `+ unblock(user: User)`
- `+ deleteAccount()`
- `+ exportData()`

<a id="omezeni-user"></a>**Omezení**

- *celá třída*: `temporaryLocation je vyplněna ⇔ temporaryLocationValidUntil je vyplněno`
- *celá třída*: `status == DELETED ⇒ osobní údaje jsou anonymizované`
- *celá třída*: `vypsat akci, založit skupinu a žádat o účast smí jen /isEmailVerified`
- *celá třída*: `pořádat a žádat nesmí uživatel se status ≠ ACTIVE`
- *blockedUsers*: `user ∉ blockedUsers`
- *birthDate*: `/age >= 18 při registraci`
- *email*: `email je unikátní`

**Odkazují sem:** [Event](Model-Akce#event).coOrganizers, [Event](Model-Akce#event).organizer, [Participation](Model-Akce#participation).user, [BoardPost](Model-Akce#boardpost).author, [ParticipationRequest](Model-Akce#participationrequest).user, [GroupMembership](Model-Skupiny#groupmembership).user, [MembershipRequest](Model-Skupiny#membershiprequest).user, [Report](Model-Moderace#report).reporter, [Report](Model-Moderace#report).targetUser, [DataRequest](Model-Moderace#datarequest).user

---

## UserInterest

třída v balíčku `users` · diagram [Uživatel](#diagram)

**Vazby**

| Role | Cílová třída | Násobnost | Druhý konec | Druh |
|---|---|---|---|---|
| `+activity` | [Activity](Model-Akce#activity) | `1` | `*` | asociace |
| `+level` | [Level](Model-Akce#level) | `0..1` | `*` | asociace |

<a id="omezeni-userinterest"></a>**Omezení**

- *celá třída*: `uživatel má každou aktivitu v interests nejvýš jednou`

**Odkazují sem:** [User](#user).interests
