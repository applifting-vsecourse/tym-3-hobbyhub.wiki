[Doménový model](Domenovy-model) › **Abstraktní předci** · balíček `abstract` · 1 prvků

Balíčky: [Akce](Model-Akce) · [Uživatelé](Model-Uzivatele) · [Skupiny](Model-Skupiny) · [Moderace](Model-Moderace) · **Abstraktní předci** · [Datové typy](Model-Datove-typy) · [Výčty](Model-Vycty)

**Obsah:** [Request](#request)

---

## Request

`«abstract»` · třída v balíčku `abstract` · potomci: [ParticipationRequest](Model-Akce#participationrequest), [MembershipRequest](Model-Skupiny#membershiprequest) · diagram [Akce](Model-Akce#diagram), [Skupiny](Model-Skupiny#diagram)

**Atributy**

| Atribut | Typ | Násobnost | Poznámka |
|---|---|---|---|
| `+status` | [RequestStatus](Model-Vycty#requeststatus) | `1` |  |
| `+message` | `string` | `0..1` |  |
| `+requestedAt` | [datetime](Model-Datove-typy#datetime) | `1` |  |
| `+decidedAt` | [datetime](Model-Datove-typy#datetime) | `0..1` |  |
| `+rejectionReason` | `string` | `0..1` |  |

**Operace**

- `+ approve()`
- `+ reject()`
