[Doménový model](Domenovy-model) › **Výčty** · balíček `enums` · 18 prvků

Balíčky: [Akce](Model-Akce) · [Uživatelé](Model-Uzivatele) · [Skupiny](Model-Skupiny) · [Moderace](Model-Moderace) · [Abstraktní předci](Model-Abstraktni-predci) · [Datové typy](Model-Datove-typy) · **Výčty**

**Obsah:** [ApprovalMode](#approvalmode) · [DataRequestType](#datarequesttype) · [EventStatus](#eventstatus) · [EventVisibility](#eventvisibility) · [FillState](#fillstate) · [Gender](#gender) · [GroupRole](#grouprole) · [GroupStatus](#groupstatus) · [GroupVisibility](#groupvisibility) · [Language](#language) · [NotificationType](#notificationtype) · [ParticipationStatus](#participationstatus) · [PromotionSource](#promotionsource) · [ReactionType](#reactiontype) · [ReportStatus](#reportstatus) · [RequestStatus](#requeststatus) · [UserStatus](#userstatus) · [VenueType](#venuetype)

---

## ApprovalMode

`«enumeration»` · výčet v balíčku `enums`

**Literály:** `MANUAL`, `AUTOMATIC`

**Použito jako typ:** [Event](Model-Akce#event).approvalMode, [Group](Model-Skupiny#group).approvalMode

---

## DataRequestType

`«enumeration»` · výčet v balíčku `enums`

**Literály:** `EXPORT`, `DELETION`

**Použito jako typ:** [DataRequest](Model-Moderace#datarequest).type

---

## EventStatus

`«enumeration»` · výčet v balíčku `enums`

**Literály:** `DRAFT`, `PUBLISHED`, `CANCELLED`, `FINISHED`, `NOT_HELD`

**Použito jako typ:** [Event](Model-Akce#event).status

---

## EventVisibility

`«enumeration»` · výčet v balíčku `enums`

**Literály:** `PUBLIC`, `GROUP_ONLY`, `PRIVATE`

**Použito jako typ:** [Event](Model-Akce#event).visibility

---

## FillState

`«enumeration»` · výčet v balíčku `enums`

**Literály:** `BELOW_MINIMUM`, `MINIMUM_REACHED`, `FULL`

**Použito jako typ:** [Event](Model-Akce#event).fillState

---

## Gender

`«enumeration»` · výčet v balíčku `enums`

**Literály:** `MALE`, `FEMALE`

**Použito jako typ:** [User](Model-Uzivatele#user).gender

---

## GroupRole

`«enumeration»` · výčet v balíčku `enums`

**Literály:** `OWNER`, `ADMIN`, `MEMBER`

**Použito jako typ:** [GroupMembership](Model-Skupiny#groupmembership).role

---

## GroupStatus

`«enumeration»` · výčet v balíčku `enums`

**Literály:** `ACTIVE`, `CANCELLED`

**Použito jako typ:** [Group](Model-Skupiny#group).status

---

## GroupVisibility

`«enumeration»` · výčet v balíčku `enums`

**Literály:** `PUBLIC`, `PRIVATE`

**Použito jako typ:** [Group](Model-Skupiny#group).visibility

---

## Language

`«enumeration»` · výčet v balíčku `enums`

**Literály:** `CS`, `EN`

**Použito jako typ:** [User](Model-Uzivatele#user).preferredLanguage

---

## NotificationType

`«enumeration»` · výčet v balíčku `enums` · diagram [Uživatel](Model-Uzivatele#diagram)

**Literály:** `NEW_REQUESTS`, `PARTICIPANT_CANCELLED`, `REQUEST_DECIDED`, `CONFIRMATION_PROMPT`, `SPOT_AVAILABLE`, `GROUP_INVITATION`, `EVENT_BOARD`, `ONBOARDING_SERIES`, `MONTHLY_RECOMMENDATION`

**Použito jako typ:** [User](Model-Uzivatele#user).disabledNotifications

---

## ParticipationStatus

`«enumeration»` · výčet v balíčku `enums`

**Literály:** `APPROVED`, `WAITLISTED`, `CANCELLED`, `ATTENDED`, `NO_SHOW`, `INVITED`, `DECLINED`

**Použito jako typ:** [Participation](Model-Akce#participation).status

---

## PromotionSource

`«enumeration»` · výčet v balíčku `enums`

**Literály:** `FREE_MONTHLY`, `PACKAGE`

**Použito jako typ:** [Promotion](Model-Akce#promotion).source

---

## ReactionType

`«enumeration»` · výčet v balíčku `enums`

**Literály:** `LIKE`, `THUMBS_UP`, `HEART`, `THUMBS_DOWN`

**Použito jako typ:** [Reaction](Model-Akce#reaction).type

---

## ReportStatus

`«enumeration»` · výčet v balíčku `enums`

**Literály:** `NEW`, `IN_PROGRESS`, `RESOLVED`

**Použito jako typ:** [Report](Model-Moderace#report).status

---

## RequestStatus

`«enumeration»` · výčet v balíčku `enums`

**Literály:** `PENDING`, `APPROVED`, `REJECTED`, `WITHDRAWN`, `CLOSED`

**Použito jako typ:** [Request](Model-Abstraktni-predci#request).status

---

## UserStatus

`«enumeration»` · výčet v balíčku `enums`

**Literály:** `ACTIVE`, `RESTRICTED`, `BLOCKED`, `DELETED`

**Použito jako typ:** [User](Model-Uzivatele#user).status

---

## VenueType

`«enumeration»` · výčet v balíčku `enums`

**Literály:** `PUBLIC_VENUE`, `PRIVATE_VENUE`, `ONLINE`

**Použito jako typ:** [Event](Model-Akce#event).venueType
