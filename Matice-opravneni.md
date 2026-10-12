[Doménový model](Domenovy-model) › **Matice oprávnění**

Kdo smí v HobbyHubu co udělat. Matice vychází z [doménového modelu](Domenovy-model): role jsou odvozené z vazeb a výčtů (`Event.organizer`, `Event.coOrganizers`, `ParticipationStatus`, `GroupRole`, třída `Administrator`), oprávnění z operací a omezení tříd.

**Legenda**

| Značka | Význam |
|---|---|
| ✅ | smí |
| ◐ | smí jen za podmínek ve sloupci *Podmínky* |
| ❌ | nesmí |
| **model** | pravidlo je přímo v modelu (omezení, komentář nebo operace) |
| **návrh** | model to neurčuje; jde o rozumný výchozí stav, který je potřeba potvrdit se zadavatelem |

**Společné předpoklady**

- *Uživatel* znamená přihlášeného uživatele se stavem `ACTIVE` a ověřeným e-mailem. Model říká, že vypsat akci, založit skupinu a žádat o účast smí jen uživatel s ověřeným e-mailem, a že pořádat a žádat nesmí uživatel se stavem jiným než `ACTIVE` (omezení třídy [User](Model-Uzivatele#user)). **model**
- Role se sčítají: organizátor je zároveň uživatel, vlastník skupiny je zároveň člen.
- [Administrator](Model-Moderace#administrator) je v modelu samostatná třída, ne druh uživatele. Administrátor proto spravuje platformu, ale sám se neúčastní akcí ani skupin.

## Akce

Role: **Host** = nepřihlášený návštěvník · **Uživ.** = přihlášený uživatel bez vztahu k akci · **Účast.** = účastník ve stavu `APPROVED` · **Spoluorg.** = člen `coOrganizers` · **Org.** = `organizer` · **Spr. sk.** = vlastník nebo správce (`OWNER`/`ADMIN`) skupiny, pod kterou akce patří · **Admin** = administrátor platformy

| Činnost | Host | Uživ. | Účast. | Spoluorg. | Org. | Spr. sk. | Admin | Podmínky | Zdroj |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|---|
| Zobrazit veřejnou akci (`PUBLIC`) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | akce není skrytá (`isHidden`) | návrh |
| Zobrazit akci jen pro skupinu (`GROUP_ONLY`) | ❌ | ◐ | ✅ | ✅ | ✅ | ✅ | ✅ | uživatel je členem `event.group` | návrh |
| Zobrazit soukromou akci (`PRIVATE`) | ❌ | ◐ | ✅ | ✅ | ✅ | ❌ | ✅ | jen přes pozvánku nebo odkaz s `inviteToken` (F-05.2, F-05.4) | návrh |
| Vidět přesnou adresu u `PRIVATE_VENUE` | ❌ | ❌ | ✅ | ✅ | ✅ | ❌ | ✅ | přesná adresa jen pro `APPROVED` | model |
| Vidět odkaz na online akci (`onlineUrl`) | ❌ | ❌ | ✅ | ✅ | ✅ | ❌ | ✅ | `onlineUrl` vidí jen účastníci `APPROVED` | model |
| Vytvořit a zveřejnit akci (`publish`) | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ověřený e-mail, `ACTIVE`; `startAt` v budoucnosti; online akce jen s `onlineUrl` | model |
| Upravit akci | ❌ | ❌ | ❌ | ◐ | ◐ | ❌ | ❌ | jen do `startAt`; `freeCancellationHours` lze po zveřejnění jen prodloužit | model (podmínky), návrh (role) |
| Zrušit akci (`cancel`) | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | s důvodem `CancellationReason` | návrh |
| Přidat nebo odebrat spoluorganizátora | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | organizátor nesmí být sám ve `coOrganizers` | model (podmínka), návrh (role) |
| Předat organizátorství (`transferOrganizer`) | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | | návrh |
| Zkopírovat akci na jiný termín (`copyToDate`) | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ | ❌ | | návrh |
| Požádat o účast | ❌ | ◐ | ❌ | ❌ | ❌ | ◐ | ❌ | ověřený e-mail; není blokován organizátorem; `/freeSpots > 0`; akce `PUBLISHED` a v budoucnosti; nejvýš jedna čekající žádost | model |
| Schválit nebo zamítnout žádost o účast | ❌ | ❌ | ❌ | ◐ | ✅ | ❌ | ❌ | „O approve nebo reject rozhoduje organizátor akce“; spoluorganizátor jen pokud to zadavatel potvrdí | model (org.), návrh (spoluorg.) |
| Pozvat člena skupiny (`inviteMember`) | ❌ | ❌ | ❌ | ✅ | ✅ | ◐ | ❌ | jen před `startAt` a při `/freeSpots > 0`; pozvaný musí být členem `event.group` | model (podmínky), návrh (role) |
| Přijmout nebo odmítnout pozvánku či nabídku z pořadníku (`accept`, `decline`) | ❌ | ◐ | ◐ | ❌ | ❌ | ❌ | ❌ | jen dotčený uživatel ve stavu `INVITED` nebo náhradník; do `offerExpiresAt` | model |
| Měnit pořadí v pořadníku (`moveInWaitlist`) | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ | ❌ | | návrh |
| Zrušit vlastní účast | ❌ | ❌ | ✅ | ✅ | ❌ | ❌ | ❌ | po `freeCancellationHours` jde o pozdní odhlášení (`isLateCancellation`); organizátor musí akci předat nebo zrušit | návrh |
| Potvrdit konání a docházku (`confirmHeld`, `ATTENDED`/`NO_SHOW`) | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ | ❌ | po skončení akce | návrh |
| Zobrazit statistiky účastníků (`getParticipantStats`) | ❌ | ❌ | ◐ | ✅ | ✅ | ❌ | ❌ | jen při `approvedCount >= 3` (F-06.7) | model (podmínka), návrh (role) |
| Psát na nástěnku akce (`BoardPost`, anketa) | ❌ | ❌ | ❌ | ✅ | ✅ | ✅ | ❌ | autor je organizátor, spoluorganizátor, nebo `OWNER`/`ADMIN` skupiny akce | model |
| Reagovat na příspěvek a hlasovat v anketě | ❌ | ❌ | ✅ | ✅ | ✅ | ❌ | ❌ | reaguje účast (`Participation`) na téže akci | model |
| Hodnotit akci (`EventReview`) | ❌ | ❌ | ◐ | ❌ | ❌ | ❌ | ❌ | jen při `ATTENDED`, 1–5 hvězd, do lhůty po `endAt` | model |
| Hodnotit účastníka (`ParticipantReview`) | ❌ | ❌ | ❌ | ◐ | ✅ | ❌ | ❌ | hodnocený je `ATTENDED`; spoluorganizátor jen po potvrzení | model (org.), návrh (spoluorg.) |
| Topovat akci (`Promotion`) | ❌ | ❌ | ❌ | ❌ | ◐ | ❌ | ❌ | zdarma nejvýš 3× za kalendářní měsíc, jinak z koupeného balíčku | model |
| Nahlásit akci (`Report`) | ❌ | ✅ | ✅ | ❌ | ❌ | ✅ | ❌ | nahlašuje přihlášený uživatel (`reporter` je povinný); organizátor vlastní akci nenahlašuje | model (přihlášení), návrh (role) |
| Skrýt akci (`isHidden`) | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | skrytí akce správcem (F-11.3, F-11.4) | model |

## Skupiny

Role: **Host** · **Uživ.** = přihlášený uživatel, který není členem · **Člen** = `MEMBER` · **Správce** = `ADMIN` · **Vlastník** = `OWNER` · **Admin** = administrátor platformy

| Činnost | Host | Uživ. | Člen | Správce | Vlastník | Admin | Podmínky | Zdroj |
|---|:-:|:-:|:-:|:-:|:-:|:-:|---|---|
| Zobrazit veřejnou skupinu | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | skupina není skrytá (`isHidden`) | návrh |
| Zobrazit soukromou skupinu (`PRIVATE`) | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ | soukromá skupina se nezobrazuje veřejně | model |
| Založit skupinu | ❌ | ✅ | ✅ | ✅ | ✅ | ❌ | ověřený e-mail, `ACTIVE` | model |
| Požádat o členství (`MembershipRequest`) | ❌ | ◐ | ❌ | ❌ | ❌ | ❌ | skupina `PUBLIC` a `ACTIVE`; ověřený e-mail; není blokován vlastníkem ani správcem; nejvýš jedna čekající žádost; odpověď na `applicationQuestion`, je-li povinná | model |
| Vstoupit přes pozvánku (`joinByInvite`) | ❌ | ◐ | ❌ | ❌ | ❌ | ❌ | platný `inviteToken`; skupina není zrušená | model (operace), návrh (podmínky) |
| Schválit nebo zamítnout žádost o členství | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ | | návrh |
| Vygenerovat nebo zneplatnit pozvánku | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ | | návrh |
| Upravit údaje skupiny | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ | | návrh |
| Vytvořit akci pro skupinu (`GROUP_ONLY`) | ❌ | ❌ | ◐ | ✅ | ✅ | ❌ | skupina `ACTIVE`; zda smí i běžný člen, rozhodne zadavatel | model (stav), návrh (role) |
| Psát na nástěnku akcí skupiny | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ | | model |
| Odebrat člena (`removeMember`) | ❌ | ❌ | ❌ | ◐ | ✅ | ❌ | správce odebírá jen běžné členy | návrh |
| Povýšit nebo sesadit správce | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | | návrh |
| Předat vlastnictví (`transferOwnership`) | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | skupina má vždy právě jednoho vlastníka | model |
| Opustit skupinu | ❌ | ❌ | ✅ | ✅ | ❌ | ❌ | vlastník nemůže odejít, dokud nepředá správu | model |
| Zrušit skupinu (`cancel`) | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | volitelně zruší i budoucí akce; pak nevznikají nové akce ani členství | model (následky), návrh (role) |

## Účet a moderace

| Činnost | Host | Uživatel | Admin | Podmínky | Zdroj |
|---|:-:|:-:|:-:|---|---|
| Zaregistrovat se | ✅ | ❌ | ❌ | věk alespoň 18 let; unikátní e-mail; souhlas s podmínkami | model |
| Ověřit e-mail, dokončit onboarding | ❌ | ✅ | ❌ | jen vlastní účet | model (operace) |
| Upravit vlastní profil a zájmy | ❌ | ✅ | ❌ | každá aktivita v zájmech nejvýš jednou | model (podmínka), návrh (role) |
| Blokovat a odblokovat jiného uživatele | ❌ | ✅ | ❌ | nelze blokovat sám sebe | model |
| Koupit balíček topování | ❌ | ✅ | ❌ | jen aktivní balíček (`isActive`) | návrh |
| Požádat o export nebo smazání dat (`DataRequest`) | ❌ | ✅ | ❌ | | model |
| Vyřídit žádost o export nebo smazání dat | ❌ | ❌ | ✅ | vyřízení zapisuje `resolvedBy` a `resolvedAt` | model |
| Nahlásit uživatele | ❌ | ✅ | ❌ | nelze nahlásit sám sebe | model |
| Převzít a vyřešit nahlášení (`Report`) | ❌ | ❌ | ✅ | vyřešení vyplní `resolvedAt` a poznámku | model |
| Omezit nebo zablokovat účet (`RESTRICTED`, `BLOCKED`) | ❌ | ❌ | ✅ | | návrh |
| Skrýt akci nebo skupinu (`isHidden`) | ❌ | ❌ | ✅ | | model (akce), návrh (skupina) |
| Spravovat číselníky (aktivity, kategorie, úrovně, důvody zrušení a nahlášení, balíčky) | ❌ | ❌ | ✅ | | návrh |
| Číst auditní log (`AuditLogEntry`) | ❌ | ❌ | ✅ | záznam vzniká u každého zásahu administrátora | návrh |

## Otevřené otázky pro zadavatele

Řádky označené **návrh** jsou místa, kde model mlčí. Nejvíc ovlivní návrh obrazovek tyto:

1. Co přesně smí spoluorganizátor: upravovat akci, schvalovat žádosti, hodnotit účastníky?
2. Smí běžný člen skupiny vytvořit akci jen pro skupinu, nebo jen správce a vlastník?
3. Co vidí nepřihlášený návštěvník: celý detail veřejné akce, nebo jen náhled?
4. Smí správce skupiny odebrat jiného správce?
5. Co se stane s akcí, když se organizátor chce odhlásit: musí ji předat, nebo ji může nechat spoluorganizátorovi?
