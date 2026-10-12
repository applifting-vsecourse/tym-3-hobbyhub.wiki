[Doménový model](Domenovy-model) › **Akce** · balíček `events` · 15 prvků

Balíčky: **Akce** · [Uživatelé](Model-Uzivatele) · [Skupiny](Model-Skupiny) · [Moderace](Model-Moderace) · [Abstraktní předci](Model-Abstraktni-predci) · [Datové typy](Model-Datove-typy) · [Výčty](Model-Vycty)

## Diagram

[![Diagram tříd Akce](images/domenovy-model/Event.png)](images/domenovy-model/Event.png)

*Kliknutím na obrázek ho otevřete v plné velikosti.*

**Obsah:** [Activity](#activity) · [ActivityCategory](#activitycategory) · [BoardPost](#boardpost) · [CancellationReason](#cancellationreason) · [Event](#event) · [EventReview](#eventreview) · [Level](#level) · [ParticipantReview](#participantreview) · [Participation](#participation) · [ParticipationRequest](#participationrequest) · [Poll](#poll) · [PollOption](#polloption) · [Promotion](#promotion) · [Reaction](#reaction) · [Review](#review)

---

## Activity

třída v balíčku `events` · diagram [Akce](#diagram), [Skupiny](Model-Skupiny#diagram), [Uživatel](Model-Uzivatele#diagram)

**Atributy**

| Atribut | Typ | Násobnost | Poznámka |
|---|---|---|---|
| `+name` | `string` | `1` |  |
| `+icon` | `string` | `1` |  |
| `+defaultMinParticipants` | `integer` | `1` |  |
| `+defaultMaxParticipants` | `integer` | `1` |  |
| `+isActive` | `boolean` | `1` |  |

**Vazby**

| Role | Cílová třída | Násobnost | Druhý konec | Druh |
|---|---|---|---|---|
| `+category` | [ActivityCategory](#activitycategory) | `1` | `*` | asociace |

**Odkazují sem:** [Event](#event).activity, [UserInterest](Model-Uzivatele#userinterest).activity, [Group](Model-Skupiny#group).activity

---

## ActivityCategory

třída v balíčku `events` · diagram [Akce](#diagram)

**Atributy**

| Atribut | Typ | Násobnost | Poznámka |
|---|---|---|---|
| `+name` | `string` | `1` |  |

**Odkazují sem:** [Activity](#activity).category

---

## BoardPost

třída v balíčku `events` · diagram [Akce](#diagram)

**Atributy**

| Atribut | Typ | Násobnost | Poznámka |
|---|---|---|---|
| `+text` | `string` | `1` |  |
| `+link` | `string` | `0..1` |  |
| `+/isSystem` | `boolean` | `1` | *odvozený*: `Systémové příspěvky při změně času / místa a zrušení. Odvodí se z absence atributu author.` |
| `+createdAt` | [datetime](Model-Datove-typy#datetime) | `1` |  |
| `+updatedAt` | [datetime](Model-Datove-typy#datetime) | `0..1` |  |

**Vazby**

| Role | Cílová třída | Násobnost | Druhý konec | Druh |
|---|---|---|---|---|
| `+author` | [User](Model-Uzivatele#user) | `0..1` | `*` | asociace |
| `+reaction` | [Reaction](#reaction) | `*` | `1` | **kompozice** |
| `+poll` | [Poll](#poll) | `0..1` | `1` | **kompozice** |

<a id="omezeni-boardpost"></a>**Omezení**

- *celá třída*: `autor BoardPost je organizer, coOrganizer, nebo OWNER / ADMIN skupiny akce`

**Odkazují sem:** [Event](#event).boardPosts

---

## CancellationReason

třída v balíčku `events` · diagram [Akce](#diagram)

**Atributy**

| Atribut | Typ | Násobnost | Poznámka |
|---|---|---|---|
| `+name` | `string` | `1` |  |

**Odkazují sem:** [Event](#event).cancellationReason

---

## Event

třída v balíčku `events` · diagram [Akce](#diagram), [Skupiny](Model-Skupiny#diagram), [Moderace](Model-Moderace#diagram)

> Odpovídá Akci vytvořené organizátorem.

**Atributy**

| Atribut | Typ | Násobnost | Poznámka |
|---|---|---|---|
| `+approvalMode` | [ApprovalMode](Model-Vycty#approvalmode) | `1` | F-05.5<br>výchozí `MANUAL` |
| `+/approvedCount` | `integer` | `1` | *odvozený*: `Počet Participation ve stavu APPROVED` |
| `+/averageRating` | [decimal](Model-Datove-typy#decimal) | `0..1` | *odvozený*: `Průměr stars všech EventReview účastí akce; prázdný, dokud žádné hodnocení není` |
| `+cancelledAt` | [datetime](Model-Datove-typy#datetime) | `0..1` |  |
| `+confirmationRequestDaysBefore` | `integer` | `0..1` |  |
| `+contributionAmount` | [decimal](Model-Datove-typy#decimal) | `0..1` | F-05.1 příspěvek na místo (jen informace), F-02.1 filtr cena za místo |
| `+createdAt` | [datetime](Model-Datove-typy#datetime) | `1` |  |
| `+description` | `string` | `1` |  |
| `+endAt` | [datetime](Model-Datove-typy#datetime) | `1` | [1× omezení](#omezeni-event) |
| `+equipment` | `string` | `0..1` |  |
| `+externalChatUrl` | `string` | `0..1` | F-06.5 odkaz na externí skupinový chat, pokud ho organizátor vyplnil |
| `+fillDeadlineHours` | `integer` | `1` | F-05.1 uzávěrka naplnění (X hodin před začátkem) |
| `+freeCancellationHours` | `integer` | `0..1` | [1× omezení](#omezeni-event) |
| `+/freeSpots` | `integer` | `1` | *odvozený*: `= maxParticipants - /occupiedSpots - místo drží účast ve stavu APPROVED a účast ve stavu INVITED nebo WAITLISTED, jejíž offerExpiresAt ještě neuplynulo` |
| `+imageUrl` | `string` | `0..1` | F-02.4 ilustrační obrázek |
| `+inviteToken` | `string` | `0..1` | F-05.2 soukromá akce přes pozvánku / odkaz F-05.4 |
| `+isHidden` | `boolean` | `1` | F-11.3, F-11.4 skrytí akce správcem |
| `+/isPromoted` | `boolean` | `1` | *odvozený*: `existuje aktivní Promotion?` |
| `+location` | [Location](Model-Datove-typy#location) | `0..1` | [1× omezení](#omezeni-event) |
| `+maxParticipants` | `integer` | `1` |  |
| `+minParticipants` | `integer` | `1` | [1× omezení](#omezeni-event) |
| `+/missingToMinimum` | `integer` | `1` | *odvozený*: `max(0, minParticipants - /occupiedSpots)` |
| `+notes` | `string` | `0..1` |  |
| `+externalOccupiedSpots` | `integer` | `1` | [1× omezení](#omezeni-event) |
| `+publishedAt` | [datetime](Model-Datove-typy#datetime) | `0..1` |  |
| `+startAt` | [datetime](Model-Datove-typy#datetime) | `1` |  |
| `+status` | [EventStatus](Model-Vycty#eventstatus) | `1` |  |
| `+title` | `string` | `1` |  |
| `+updatedAt` | [datetime](Model-Datove-typy#datetime) | `0..1` |  |
| `+venueType` | [VenueType](Model-Vycty#venuetype) | `1` |  |
| `+visibility` | [EventVisibility](Model-Vycty#eventvisibility) | `1` | [1× omezení](#omezeni-event) |
| `+onlineUrl` | `string` | `0..1` | [2× omezení](#omezeni-event) |
| `+/occupiedSpots` | `integer` | `1` | *odvozený*: `= externalOccupiedSpots + /approvedCount`<br>[1× omezení](#omezeni-event) |
| `+/fillState` | [FillState](Model-Vycty#fillstate) | `1` | *odvozený* |

**Vazby**

| Role | Cílová třída | Násobnost | Druhý konec | Druh |
|---|---|---|---|---|
| `+activity` | [Activity](#activity) | `1` | `*` | asociace |
| `+boardPosts` | [BoardPost](#boardpost) | `*` | `1` | **kompozice** |
| `+cancellationReason` | [CancellationReason](#cancellationreason) | `0..1` | `*` | asociace |
| `+coOrganizers` | [User](Model-Uzivatele#user) | `*` | `*` | asociace<br>[1× omezení](#omezeni-event) |
| `+copiedFrom` | [Event](#event) | `0..1` | `*` | asociace |
| `+level` | [Level](#level) | `0..1` | `*` | asociace |
| `+organizer` | [User](Model-Uzivatele#user) | `1` | `*` | asociace |
| `+participations` | [Participation](#participation) | `*` | `1` | **kompozice** |
| `+promotions` | [Promotion](#promotion) | `*` | `1` | **kompozice** |
| `+requests` | [ParticipationRequest](#participationrequest) | `*` | `1` | **kompozice** |
| `+group` | [Group](Model-Skupiny#group) | `0..1` | `*` (events) | asociace |

**Operace**

- `+ addCoOrganizer(user: User)`
- `+ cancel(reason: CancellationReason)`
- `+ copyToDate(startAt: datetime): Event`
- `+ getParticipantStats(): ParticipantStats` — F-06.7 medián věku a poměr pohlaví, jen od 3 schválených účastníků
- `+ inviteMember(user: User): Participation`
- `+ joinAsOrganizer(user: User): Participation` — Vytvoří účast bez žádosti - rovnou ve stavu APPROVED, bez pozvánky a bez schvalování.
- `+ moveInWaitlist(p: Participation, position: integer)` — Změna pořadníku.
- `+ publish()`
- `+ removeCoOrganizer(user: User)`
- `+ transferOrganizer(newOrganizer: User)`
- `+ confirmHeld(held: boolean)`

<a id="omezeni-event"></a>**Omezení**

- *celá třída*: `akci nelze editovat po startAt`
- *celá třída*: `venueType == ONLINE ⇔ location je prázdná`
- *coOrganizers*: `organizer ∉ coOrganizers`
- *endAt*: `endAt > startAt`
- *freeCancellationHours*: `po zveřejnění lze freeCancellationHours jen prodloužit`
- *location*: `přesná adresa jen pro APPROVED u PRIVATE_VENUE`
- *minParticipants*: `minParticipants <= maxParticipants`
- *externalOccupiedSpots*: `externalOccupiedSpots >= 0`
- *visibility*: `visibility == GROUP_ONLY ⇒ group is defined`
- *onlineUrl*: `onlineUrl jen při venueType == ONLINE`
- *onlineUrl*: `onlineUrl vidí jen účastníci ve stavu APPROVED`
- *occupiedSpots*: `/occupiedSpots <= maxParticipants`
- *getParticipantStats()*: `approvedCount >= 3`
- *inviteMember()*: `pozvat lze jen před event.startAt a jen když event./freeSpots > 0`
- *publish()*: `startAt je v budoucnosti`
- *publish()*: `publikovat lze online akci jen s vyplněným onlineUrl`

**Odkazují sem:** [Group](Model-Skupiny#group).events, [Report](Model-Moderace#report).targetEvent

---

## EventReview

třída v balíčku `events` · dědí z [Review](#review) · diagram [Akce](#diagram)

> účastník hodnotí akci (F-06.6); vstupuje do hodnocení organizátora a skupiny

**Atributy**

| Atribut | Typ | Násobnost | Poznámka |
|---|---|---|---|
| `+comment` | `string` | `0..1` |  |

**Odkazují sem:** [Participation](#participation).eventReview

---

## Level

třída v balíčku `events` · diagram [Akce](#diagram), [Uživatel](Model-Uzivatele#diagram)

**Atributy**

| Atribut | Typ | Násobnost | Poznámka |
|---|---|---|---|
| `+name` | `string` | `1` |  |
| `+order` | `integer` | `1` |  |

**Odkazují sem:** [Event](#event).level, [UserInterest](Model-Uzivatele#userinterest).level

---

## ParticipantReview

třída v balíčku `events` · dědí z [Review](#review) · diagram [Akce](#diagram)

> organizátor hodnotí chování účastníka (F-06.6); vstupuje do skóre spolehlivosti (F-10.5)

**Odkazují sem:** [Participation](#participation).participantReview

---

## Participation

třída v balíčku `events` · diagram [Akce](#diagram)

**Atributy**

| Atribut | Typ | Násobnost | Poznámka |
|---|---|---|---|
| `+status` | [ParticipationStatus](Model-Vycty#participationstatus) | `1` |  |
| `+waitlistPosition` | `integer` | `0..1` |  |
| `+offerExpiresAt` | [datetime](Model-Datove-typy#datetime) | `0..1` | Lhůta na přijetí - pro náhradníka (F-05.9) i pro pozvaného člena skupiny |
| `+confirmedAt` | [datetime](Model-Datove-typy#datetime) | `0..1` |  |
| `+cancelledAt` | [datetime](Model-Datove-typy#datetime) | `0..1` |  |
| `+isLateCancellation` | `boolean` | `1` |  |
| `+checkInCode` | `string` | `0..1` |  |

**Vazby**

| Role | Cílová třída | Násobnost | Druhý konec | Druh |
|---|---|---|---|---|
| `+user` | [User](Model-Uzivatele#user) | `1` | `*` | asociace |
| `+eventReview` | [EventReview](#eventreview) | `0..1` | `1` | **kompozice** |
| `+participantReview` | [ParticipantReview](#participantreview) | `0..1` | `1` | **kompozice** |
| `+request` | [ParticipationRequest](#participationrequest) | `0..1` | `0..1` (participation) | asociace |

**Operace**

- `+ accept()`
- `+ decline()`

<a id="omezeni-participation"></a>**Omezení**

- *celá třída* (Konzistence): `request je vyplněn ⇒ user == request.user`
- *celá třída*: `request je prázdný ∧ user je vyplněn ⇒ user = event.organizer ∨ user ∈ event.coOrganizers ∨ user je pozvaný člen event.group`
- *celá třída*: `status == INVITED ⇒ offerExpiresAt je vyplněn ∧ request je prázdný`
- *celá třída*: `status == WAITLISTED ⇔ waitlistPosition je vyplněn`

**Odkazují sem:** [Event](#event).participations, [PollOption](#polloption).votes, [Reaction](#reaction).participant, [ParticipationRequest](#participationrequest).participation

---

## ParticipationRequest

třída v balíčku `events` · dědí z [Request](Model-Abstraktni-predci#request) · diagram [Akce](#diagram)

> Žádost o přidání na akci. O approve nebo reject rozhoduje organizátor akce.

**Vazby**

| Role | Cílová třída | Násobnost | Druhý konec | Druh |
|---|---|---|---|---|
| `+user` | [User](Model-Uzivatele#user) | `1` | `*` | asociace |
| `+participation` | [Participation](#participation) | `0..1` | `0..1` (request) | asociace |

<a id="omezeni-participationrequest"></a>**Omezení**

- *celá třída*: `status == APPROVED ⇔ participation existuje`
- *celá třída*: `decidedAt je vyplněn ⇔ status != PENDING`
- *celá třída*: `rejectionReason jen při status == REJECTED`
- *celá třída*: `uživatel má u jedné akce nejvýš jednu žádost ve stavu PENDING`
- *celá třída*: `user není blokován event.organizer`
- *celá třída*: `user má ověřený e-mail`
- *celá třída*: `novou žádost lze podat jen při /freeSpots > 0, status == PUBLISHED a startAt v budoucnosti`

**Odkazují sem:** [Event](#event).requests, [Participation](#participation).request

---

## Poll

třída v balíčku `events` · diagram [Akce](#diagram)

**Atributy**

| Atribut | Typ | Násobnost | Poznámka |
|---|---|---|---|
| `+question` | `string` | `1` |  |

**Vazby**

| Role | Cílová třída | Násobnost | Druhý konec | Druh |
|---|---|---|---|---|
| `+pollOptions` | [PollOption](#polloption) | `2..*` | `1` | **kompozice** |

**Odkazují sem:** [BoardPost](#boardpost).poll

---

## PollOption

třída v balíčku `events` · diagram [Akce](#diagram)

**Atributy**

| Atribut | Typ | Násobnost | Poznámka |
|---|---|---|---|
| `+text` | `string` | `1` |  |

**Vazby**

| Role | Cílová třída | Násobnost | Druhý konec | Druh |
|---|---|---|---|---|
| `+votes` | [Participation](#participation) | `*` | `*` | asociace |

**Odkazují sem:** [Poll](#poll).pollOptions

---

## Promotion

třída v balíčku `events` · diagram [Akce](#diagram), [Uživatel](Model-Uzivatele#diagram)

**Atributy**

| Atribut | Typ | Násobnost | Poznámka |
|---|---|---|---|
| `+startsAt` | [datetime](Model-Datove-typy#datetime) | `1` |  |
| `+endsAt` | [datetime](Model-Datove-typy#datetime) | `1` |  |
| `+source` | [PromotionSource](Model-Vycty#promotionsource) | `1` |  |

**Vazby**

| Role | Cílová třída | Násobnost | Druhý konec | Druh |
|---|---|---|---|---|
| `+purchase` | [PackagePurchase](Model-Uzivatele#packagepurchase) | `0..1` | `*` | asociace |

<a id="omezeni-promotion"></a>**Omezení**

- *celá třída*: `Promotion.source == PACKAGE ⇔ Promotion.purchase je vyplněn`
- *celá třída*: `FREE_MONTHLY nejvýš 3 za kalendářní měsíc na organizátora`

**Odkazují sem:** [Event](#event).promotions

---

## Reaction

třída v balíčku `events` · diagram [Akce](#diagram)

**Atributy**

| Atribut | Typ | Násobnost | Poznámka |
|---|---|---|---|
| `+type` | [ReactionType](Model-Vycty#reactiontype) | `1` |  |

**Vazby**

| Role | Cílová třída | Násobnost | Druhý konec | Druh |
|---|---|---|---|---|
| `+participant` | [Participation](#participation) | `1` | `*` | asociace |

<a id="omezeni-reaction"></a>**Omezení**

- *celá třída*: `participant.event == boardPost.event`

**Odkazují sem:** [BoardPost](#boardpost).reaction

---

## Review

`«abstract»` · třída v balíčku `events` · potomci: [EventReview](#eventreview), [ParticipantReview](#participantreview) · diagram [Akce](#diagram)

**Atributy**

| Atribut | Typ | Násobnost | Poznámka |
|---|---|---|---|
| `+stars` | `integer` | `1` | 1-5 hvězdiček |
| `+createdAt` | [datetime](Model-Datove-typy#datetime) | `1` |  |

<a id="omezeni-review"></a>**Omezení**

- *celá třída*: `1 <= stars <= 5`
- *celá třída*: `lze hodnotit jen při participation.status == ATTENDED`
- *celá třída*: `participation.user je vyplněn`
- *celá třída*: `createdAt <= event.endAt + lhůta na hodnocení`
