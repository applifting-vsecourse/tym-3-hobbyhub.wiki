Doménový model aplikace **HobbyHub**, vygenerovaný z exportu `hobbyhub.xmi` z Modelia.

28 tříd · 187 atributů a konců vazeb · 29 operací · 60 omezení · 18 výčtů

## Diagramy

| Diagram | Obsah |
|---|---|
| [Akce](Model-Akce#diagram) | Activity, ActivityCategory, BoardPost, CancellationReason, Event, EventReview, Level, Location, ParticipantReview, ParticipantStats, Participation, ParticipationRequest, Poll, PollOption, Promotion, Reaction, Request, Review, User |
| [Uživatel](Model-Uzivatele#diagram) | Activity, Level, Location, NotificationType, PackagePurchase, Promotion, PromotionPackage, User, UserInterest |
| [Skupiny](Model-Skupiny#diagram) | Activity, Event, Group, GroupMembership, MembershipRequest, Request, User |
| [Moderace](Model-Moderace#diagram) | Administrator, AuditLogEntry, DataRequest, Event, Report, ReportReason, User |

Kdo smí v aplikaci co udělat, popisuje [Matice oprávnění](Matice-opravneni).

## Balíčky

- **[Akce](Model-Akce)** (`events`): [Activity](Model-Akce#activity), [ActivityCategory](Model-Akce#activitycategory), [BoardPost](Model-Akce#boardpost), [CancellationReason](Model-Akce#cancellationreason), [Event](Model-Akce#event), [EventReview](Model-Akce#eventreview), [Level](Model-Akce#level), [ParticipantReview](Model-Akce#participantreview), [Participation](Model-Akce#participation), [ParticipationRequest](Model-Akce#participationrequest), [Poll](Model-Akce#poll), [PollOption](Model-Akce#polloption), [Promotion](Model-Akce#promotion), [Reaction](Model-Akce#reaction), [Review](Model-Akce#review)
- **[Uživatelé](Model-Uzivatele)** (`users`): [PackagePurchase](Model-Uzivatele#packagepurchase), [PromotionPackage](Model-Uzivatele#promotionpackage), [User](Model-Uzivatele#user), [UserInterest](Model-Uzivatele#userinterest)
- **[Skupiny](Model-Skupiny)** (`groups`): [Group](Model-Skupiny#group), [GroupMembership](Model-Skupiny#groupmembership), [MembershipRequest](Model-Skupiny#membershiprequest)
- **[Moderace](Model-Moderace)** (`moderation`): [Administrator](Model-Moderace#administrator), [AuditLogEntry](Model-Moderace#auditlogentry), [DataRequest](Model-Moderace#datarequest), [Report](Model-Moderace#report), [ReportReason](Model-Moderace#reportreason)
- **[Abstraktní předci](Model-Abstraktni-predci)** (`abstract`): [Request](Model-Abstraktni-predci#request)
- **[Datové typy](Model-Datove-typy)** (`_DataTypes`): [Location](Model-Datove-typy#location), [ParticipantStats](Model-Datove-typy#participantstats), [datetime](Model-Datove-typy#datetime), [decimal](Model-Datove-typy#decimal)
- **[Výčty](Model-Vycty)** (`enums`): [ApprovalMode](Model-Vycty#approvalmode), [DataRequestType](Model-Vycty#datarequesttype), [EventStatus](Model-Vycty#eventstatus), [EventVisibility](Model-Vycty#eventvisibility), [FillState](Model-Vycty#fillstate), [Gender](Model-Vycty#gender), [GroupRole](Model-Vycty#grouprole), [GroupStatus](Model-Vycty#groupstatus), [GroupVisibility](Model-Vycty#groupvisibility), [Language](Model-Vycty#language), [NotificationType](Model-Vycty#notificationtype), [ParticipationStatus](Model-Vycty#participationstatus), [PromotionSource](Model-Vycty#promotionsource), [ReactionType](Model-Vycty#reactiontype), [ReportStatus](Model-Vycty#reportstatus), [RequestStatus](Model-Vycty#requeststatus), [UserStatus](Model-Vycty#userstatus), [VenueType](Model-Vycty#venuetype)

## Jak číst stránky

- Násobnost `1` znamená právě jeden, `0..1` nepovinný, `*` libovolný počet.
- Lomítko před názvem (`/freeSpots`) označuje odvozený atribut; jeho výpočet je v poznámce.
- `+` je veřejný a `-` soukromý člen třídy.
- **Kompozice** znamená, že část zaniká s celkem (např. `Participation` patří k `Event`).
