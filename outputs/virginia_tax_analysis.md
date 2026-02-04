# Testing Calabresi's Direct Tax Theory Against Virginia Statutes (1779-1792)

## Summary Analysis of Virginia Tax Acts from Hening's Statutes at Large, Volumes 10-13

---

## A. Summary Statistics

### Total Tax Acts Identified: 48

These include substantive tax-imposing acts, major amendments to the revenue system, appropriations acts that catalogue revenue sources, and repeal acts that confirm terminology.

### Breakdown by tax_base_type

| Tax Base Type | Count | Percentage |
|---|---|---|
| COMPOSITE (multiple types in one act) | 30 | 62.5% |
| TRANSACTION_IMPORT | 10 | 20.8% |
| TRANSACTION_SALE (export duties) | 3 | 6.3% |
| TRANSACTION_TRANSFER (document/deed taxes) | 1 | 2.1% |
| STATUS_FACULTY (professional taxes) | 2 | 4.2% |
| OWNERSHIP_LAND | 2 | 4.2% |
| STATUS_POLL | 1 | 2.1% |
| ACTIVITY_LICENSE | 1 | 2.1% |
| CONSUMPTION | 0 | 0.0% |

**Note:** The dominance of COMPOSITE acts reflects Virginia's legislative practice of bundling many revenue sources into single omnibus acts. The 30 composite acts contain dozens of individual tax provisions that, if unbundled, would yield roughly:
- ~15 land tax provisions
- ~14 slave tax provisions
- ~14 poll tax provisions
- ~12 import duty provisions
- ~10 tonnage duty provisions
- ~8 tobacco export duty provisions
- ~10 ordinary license fee provisions
- ~8 carriage/property tax provisions
- ~6 billiard table tax provisions
- ~5 law process/document tax provisions
- ~4 professional/faculty tax provisions

### Breakdown by calabresi_prediction

| Prediction | Count | Percentage |
|---|---|---|
| MIXED (composite acts with both direct and indirect) | 30 | 62.5% |
| INDIRECT | 14 | 29.2% |
| DIRECT | 4 | 8.3% |

### Breakdown by actual_terminology

| Terminology | Count | Percentage |
|---|---|---|
| MULTIPLE (uses more than one term) | 16 | 33.3% |
| TAX_GENERIC ("tax" or "taxes" without qualifier) | 15 | 31.3% |
| DUTY ("duty" or "duties") | 11 | 22.9% |
| REVENUE ("revenue" as primary term) | 3 | 6.3% |
| LICENSE | 1 | 2.1% |

---

## B. Cross-Tabulation: The Key Test

To make this test meaningful, I separate the COMPOSITE acts into their component provisions and examine how Virginia labeled each type.

### Method
For composite acts that use MULTIPLE terminology, I track which terms Virginia applied to which types of tax base. The critical question: when Virginia distinguished between "taxes" and "duties" within the same act, did its usage track Calabresi's direct/indirect distinction?

### Primary Cross-Tabulation (Individual Provisions)

|  | Actual: TAX / LAND_TAX / POLL_TAX | Actual: DUTY / IMPOST / CUSTOMS | Actual: NONE / GENERIC / REVENUE |
|---|---|---|---|
| **Calabresi predicts DIRECT** (ownership, status, poll) | **Cell A: ~25** | **Cell B: 0** | **Cell C: ~5** |
| **Calabresi predicts INDIRECT** (transaction, activity, consumption) | **Cell D: ~6** | **Cell E: ~18** | **Cell F: ~3** |

### Cell Counts Explained

**Cell A (~25 provisions): Calabresi predicts DIRECT, Virginia uses "tax" terminology**
This is the largest confirming cell. Across the entire period, Virginia consistently used "tax" or "taxes" for:
- Land taxes (in every annual revenue act and appropriation)
- Slave taxes (similarly pervasive)
- Poll taxes on free males
- Taxes on horses, cattle, carriages (personal property ownership)
- Billiard table taxes
- Professional/faculty taxes (on clerks, attorneys, physicians)

**Cell B (0 provisions): Calabresi predicts DIRECT, but Virginia uses "duty"**
**No counterexamples found.** Virginia never called a land tax, poll tax, slave tax, or property tax a "duty" or "impost." This is the strongest finding supporting Calabresi.

**Cell C (~5 provisions): Calabresi predicts DIRECT, Virginia uses generic/no term**
Some acts simply say "taxes" without further specification, or use "revenue" as an umbrella term. These are not counterexamples; they are ambiguous.

**Cell D (~6 provisions): Calabresi predicts INDIRECT, but Virginia uses "tax"**
**These are the most important potential counterexamples.** They include:
1. **Law process taxes** (taxes on writs, deeds, probate filings, attorney admissions) - These are triggered by *transactions* (filing a deed, initiating a lawsuit) and Calabresi would predict "duty" terminology. But Virginia consistently called them "taxes." Found in 11 Hening 377 (1784), 11 Hening 438 (1784), 12 Hening 413 (1787), and 13 Hening 332 (1792).
2. **Ordinary license fees** grouped under "taxes" - When license fees appear in composite acts, they are generally grouped with property taxes under the "taxes" heading, not separated as "duties." Found across multiple annual revenue acts.

**Cell E (~18 provisions): Calabresi predicts INDIRECT, Virginia uses "duty"**
Strong confirming cell. Virginia consistently used "duty," "duties," "impost," "customs," or "tonnage" for:
- Import duties on spirits, wine, salt, tea, manufactured goods
- Export duties on tobacco
- Tonnage on vessels
- Ad valorem duties on imported merchandise
- Seamen's hospital duty

**Cell F (~3 provisions): Calabresi predicts INDIRECT, Virginia uses generic/no term**
A few acts use "revenue" or no specific term for trade-related levies. Not counterexamples, just ambiguous.

---

## C. Key Findings

### 1. Counterexamples (Potential Challenges to Calabresi)

#### Counter-Example Type 1: Law Process Taxes (Cell D)

The most significant challenge to a clean Calabresi mapping is Virginia's treatment of **document stamp taxes** (taxes on legal writs, deeds, probate filings, and attorney admissions). These are clearly triggered by *transactions* - you pay the tax when you file a deed or initiate a lawsuit. Under Calabresi's framework, these should be "indirect" (transaction-triggered), and one might expect Virginia to call them "duties."

Instead, Virginia consistently called these "taxes":
- "An act to levy certain taxes for public revenue" (11 Hening 377, 1784) - imposed on deeds, writs, and professional admissions
- "An act to explain and amend the act to levy certain taxes in aid of the public revenue" (11 Hening 438, 1784)
- Referenced as "tax on law process" in appropriation acts

**Assessment:** This is a genuine counterexample but a limited one. Document stamp taxes occupy an ambiguous position in any tax taxonomy. They could be understood as:
- Transaction taxes (you pay when you file) -> Calabresi would predict "indirect"/"duty"
- Access fees for government services -> Neither clearly direct nor indirect
- Analogous to modern filing fees, which don't fit neatly into any 18th-century category

Moreover, law process taxes were a relatively minor revenue source compared to land, slave, and import levies. Virginia may not have applied the same terminological precision to these smaller, harder-to-classify items.

#### Counter-Example Type 2: License Fees Grouped as "Taxes" (Cell D)

Ordinary (tavern) license fees and billiard table license fees are sometimes grouped with property taxes under the general heading "taxes" in composite revenue acts. Under Calabresi, an activity license would be "indirect."

**Assessment:** This is a weaker counterexample. When Virginia enacted a standalone licensing act (12 Hening 173, 1785), it used "license" terminology. The grouping under "taxes" in composite acts may reflect legislative convenience rather than conceptual classification. Furthermore, one could argue that a license fee on an *ordinary* (tavern) operates more like a tax on the *status* of being a tavern-keeper than on any particular transaction - which would make it "direct" under Calabresi.

### 2. Confirming Cases (Cells A and E)

The confirming evidence is extensive and consistent:

**For "DIRECT" items labeled "tax":**
- Land taxes: Called "land tax" or "tax on lands" in every revenue act from 1781-1792
- Slave taxes: Called "slave tax" or "tax on slaves" consistently
- Poll taxes: Called "poll tax" or "tax on free males" consistently
- Property taxes (horses, cattle, carriages): Always grouped with "taxes"
- Professional status taxes (physicians, attorneys, clerks): Called "taxes" (e.g., "impose a tax on the clerks of Courts" - 13 Hening 114)

**For "INDIRECT" items labeled "duty":**
- Import duties: Always "duty" or "duties" (e.g., "impose certain duties" - 12 Hening 289)
- Export duties: Always "duty" (e.g., "duty on tobacco exported")
- Tonnage: Always "tonnage" or "duty of tonnage"
- Customs: "customs" or "revenue arising from customs" (12 Hening 46)
- Ad valorem imports: "duty of two per cent ad valorem" (12 Hening 290)

**The title-level evidence is particularly strong.** Virginia's foundational revenue statute was consistently titled "An act for ascertaining certain **taxes and duties**, and for establishing a permanent revenue." This phrasing appears in:
- 10 Hening 501 (1781)
- 11 Hening 66 (1782)
- 11 Hening 112 (1782)
- 11 Hening 289 (1783)
- 11 Hening 300 (1783)
- 12 Hening 243 (1786)
- 13 Hening 252 (1791)

The consistent use of "taxes **AND** duties" (with the conjunction) strongly implies Virginia understood these as **two distinct categories** - not synonyms. The "taxes" in these acts cover land, slaves, polls, and personal property; the "duties" cover imports, exports, and tonnage.

### 3. Hard Cases

#### Hard Case 1: Tobacco Export Duty
Virginia consistently called the tobacco export levy a "duty" (12 Hening 288, 291; 12 Hening 452). This fits Calabresi: it's triggered by a transaction (exporting). But tobacco was Virginia's primary commodity, and the export duty functioned economically much like a production tax. If a planter always exported his tobacco, the "duty" was effectively a tax on growing tobacco - an activity/ownership-based levy. Virginia's terminology sides with Calabresi's framework (calling it a "duty"), but the economic reality is more ambiguous.

#### Hard Case 2: Commodity Tax Payments
The 1779 and 1781 acts (10 Hening 79; 10 Hening 490) imposed "taxes" payable in commodities (wheat, corn, bacon). The base was per-person (poll-like), but the payment was in goods. The 1781 act explicitly linked this to the "poll tax." Virginia called these "taxes," consistent with Calabresi's prediction for a poll-based assessment.

#### Hard Case 3: The 1786 "New Taxes" Act
The 1786 act "imposing new Taxes" (12 Hening 283) included taxes on carriages, court clerks, attorneys, physicians, houses, and retail merchant licenses. This bundles ownership-based items (carriages, houses) with status-based items (professional taxes) and activity-based items (merchant licenses) all under "Taxes." The professional items are DIRECT under Calabresi (status-based), and Virginia's use of "taxes" confirms this. The merchant license is harder - it's activity-based (INDIRECT per Calabresi) but Virginia calls it a "tax."

#### Hard Case 4: The "Tax or Duty" on Vessels
In 13 Hening 84 (1789), Virginia authorized Petersburg to "impose a reasonable tax or duty upon all vessels." The use of "tax or duty" as alternatives for the same levy suggests the terms were not always sharply distinguished for trade-related items. However, this is a municipal grant of power, not a state-level revenue act, and may reflect less precise drafting.

---

## D. Preliminary Assessment

### Does Calabresi's Theory Hold Up Against Virginia Data?

**Yes, substantially.** The Virginia evidence provides strong support for the core of Calabresi's theory, with some qualifications.

**The strongest evidence:**

1. **Virginia never called a land tax, slave tax, or poll tax a "duty."** Across 48 acts spanning 13 years, these ownership/status-based levies were invariably called "taxes." This is Cell B = 0 in the cross-tabulation, and it is the single most important finding.

2. **Virginia never called an import duty, export duty, or tonnage charge a "tax" (when using specific terminology).** When Virginia distinguished between categories, import/export/tonnage levies were always "duties," "imposts," or "customs." This is the confirming pattern in Cell E.

3. **The "taxes and duties" formulation is pervasive and consistent.** Virginia's persistent use of the conjunction "and" between "taxes" and "duties" in its revenue acts demonstrates that the legislature understood these as conceptually distinct categories. The mapping of this distinction tracks Calabresi's prediction almost exactly.

**The qualifications:**

1. **Law process taxes are a genuine counterexample** (Cell D, ~6 provisions). Document stamp taxes are transaction-triggered but called "taxes." This suggests Calabresi's theory works best for the *core* categories (land/slaves/polls vs. imports/exports/tonnage) but may not perfectly capture all edge cases. Whether document recording fees were understood as "transaction taxes" or "access fees" in the 18th century is an open question.

2. **License fees are ambiguous.** When standalone, Virginia used "license" terminology. When bundled, they fell under "taxes." A Calabresi defender could argue that license fees are really status taxes (tax on being a tavern-keeper), which would make them "direct."

3. **The generic "tax" umbrella.** Many Virginia acts used "tax" or "taxes" as a catchall term for the entire revenue system. When Virginia didn't distinguish between categories, it defaulted to "tax" - even for mixed bundles. This means "tax" is the unmarked/default term, while "duty" is the marked/specific term for trade levies.

### Strongest Counterexamples

1. **Law process taxes** (taxes on writs, deeds, filings) - called "taxes" despite being transaction-triggered
2. **Merchant license fees** grouped under "taxes" in 12 Hening 283 (1786)
3. **The "tax or duty" equivalence** for vessel charges in 13 Hening 84 (1789)

### Is It Worth Expanding to Other States?

**Yes, strongly recommended.** The Virginia evidence is compelling but has limitations:

1. **Virginia's tax vocabulary may be idiosyncratic.** Virginia was the largest and most politically influential state, and its terminology may have shaped the Framers' understanding. But the Direct Tax Clause needed to satisfy delegates from all states. Testing against Massachusetts, Pennsylvania, South Carolina, and New York would reveal whether the taxes/duties distinction was universal or Virginia-specific.

2. **The counterexamples need comparative context.** If other states also called document stamp taxes "taxes" (not "duties"), this strengthens the interpretation that the Framers understood "direct tax" to exclude document levies. If other states called them "duties," then Virginia is the outlier.

3. **States with different economic bases would provide better tests.** Virginia's economy was dominated by tobacco cultivation and land ownership, making land/slave/poll taxes the natural "default" taxes. States with more commercial economies (Massachusetts, New York) might reveal different terminological patterns.

4. **Priority states for expansion:**
   - **Massachusetts** - Different economic structure; strong intellectual tradition on taxation
   - **Pennsylvania** - Key swing state at the Convention; Benjamin Franklin's influence
   - **South Carolina** - Another plantation economy; interesting comparison with Virginia
   - **New York** - Major commercial state; Hamilton's home state and his understanding of "direct taxes" matters

---

## Appendix: Key Acts for Further Verification

The following acts are most critical and should be verified against original Hening's text:

1. **10 Hening 501 (1781)** - Foundational "taxes and duties" act
2. **11 Hening 112 (1782)** - Most comprehensive revenue revision (taxes/duties distinction)
3. **11 Hening 433 (1784)** - Appropriation separating taxes from duties by name
4. **11 Hening 377 (1784)** - Law process "taxes" (key counterexample)
5. **12 Hening 283 (1786)** - "New Taxes" including professional and license taxes
6. **12 Hening 289 (1786)** - Clean "duties" act for imports
7. **12 Hening 413 (1787)** - Most comprehensive single revenue act
8. **12 Hening 707 (1788)** - Act distinguishing "taxes" from "duties" for collection purposes
9. **13 Hening 114 (1790)** - Repeal of professional "taxes" (confirms faculty tax terminology)
10. **13 Hening 332 (1792)** - Final comprehensive "public Tax" act
