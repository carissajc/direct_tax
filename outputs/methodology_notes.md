# Methodology Notes: Virginia Tax Acts Dataset (1779-1792)

## Data Sources

### Primary Source
- **Hening's Statutes at Large**, Volumes 10-13, covering Virginia legislation from 1779-1792
- Compiled by William Waller Hening, published 1809-1823
- The standard and authoritative compilation of Virginia's colonial and early state legislation

### Access Method
- Transcriptions accessed via **USGenWeb Virginia Project** (https://usgenwebsites.org/vagenweb/hening/), which hosts chapter-by-chapter HTML transcriptions of all 13 volumes
- Transcriptions are based on Freddie L. Spradlin's work from the 1969 University of Virginia Press facsimile reprint
- Additional context from web searches about specific acts and Virginia tax history
- The John B. Robb reference guide on Virginia tax law interpretation was identified but could not be parsed (PDF format)

### Source Verification Status
- **All entries are coded as PARTIAL verification.** I accessed the web transcriptions of Hening's Statutes, which provide act titles, chapter numbers, page ranges, and substantial excerpts of statutory text. However:
  - The web transcriptions do not always include the complete text of every act
  - Page-level browsing was done via the vagenweb HTML pages, which group multiple chapters per page
  - I did not have access to full facsimile page images to verify exact page citations
  - Some chapter numbers and page citations are approximated from the table of contents and may be off by 1-2 pages

- **No entries are coded as fully verified (YES)** because I did not access original Hening's volumes or complete facsimile scans page-by-page
- **No entries are coded as memory-only (NO)** because I accessed actual transcription text for all entries

## Methodology

### Act Identification
I systematically browsed every HTML page of the vagenweb transcription for Volumes 10-13, covering:
- Volume 10: 24+ pages of chapter listings (May 1779 - Nov 1781)
- Volume 11: 26+ pages (May 1782 - Oct 1784)
- Volume 12: 32+ pages (Oct 1785 - Oct 1788)
- Volume 13: 27+ pages (Oct 1789 - Oct 1792)

For each page, I identified acts containing keywords: tax, taxes, taxation, duty, duties, impost, imposts, levy, levies, assessment, revenue, excise, tonnage, license, rate (in tax context).

### Inclusion/Exclusion Decisions

**Included:**
- All acts imposing new taxes or duties
- All acts amending the rate or base of existing taxes
- Major revenue appropriation acts (because they catalogue and label revenue sources)
- Acts repealing specific taxes (because they confirm terminology)
- Comprehensive revenue revision acts

**Excluded:**
- Pure administrative acts about tax collection timing or procedures (unless they contained terminological evidence)
- County-specific levy acts for local purposes (e.g., building courthouses), unless they illustrated important terminology
- Inspection fee acts (tobacco, flour, hemp inspection) - these are regulatory fees, not general taxes, though some had revenue implications
- Toll acts for bridges and navigation companies - these are user fees, not taxes
- Fine/penalty provisions within criminal or regulatory statutes
- Local municipal tax grants to specific towns (included a few representative examples)
- Ferry rate schedules

### Coding Decisions

#### tax_base_type
- Most Virginia revenue acts are COMPOSITE, bundling many tax bases into a single statute. I coded the act-level type as COMPOSITE and described the component bases in the description field.
- When an act dealt with a single, identifiable tax base, I used the specific category.
- The COMPOSITE coding reflects Virginia's legislative practice, not analytical laziness.

#### calabresi_prediction
- For COMPOSITE acts: coded as MIXED because they contain both direct (ownership/status) and indirect (transaction/activity) components
- For single-base acts: applied Calabresi's framework strictly
- The key question is not the act-level prediction but whether Virginia's *terminology within the act* tracks Calabresi's categories

#### actual_terminology
- Coded based on the language appearing in the act's title and, where accessible, the body text
- When an act uses multiple terms (e.g., "taxes and duties"), coded as MULTIPLE with notes
- The title is the most reliable source because the vagenweb transcriptions consistently include full titles
- Body text was available for many but not all acts

#### Ambiguity Notes
- **"Revenue"** as a term: Virginia used "revenue" as an umbrella term for all government income, not as a specific tax category. It appears in titles like "appropriating the public revenue" without distinguishing between taxes and duties.
- **"Levy"** as a term: Virginia used "levy" both as a verb (to impose a tax) and as a noun (the tax itself). It appears in property tax and poll tax contexts, rarely for import duties.
- **"Tax" vs. "taxes"**: These appear to be used interchangeably (singular for a specific levy, plural for the category or multiple levies).

## Limitations

### 1. Completeness
- I identified 48 substantive tax-related acts. Virginia enacted hundreds of acts during this period, and it is possible I missed some with tax provisions buried in non-tax-titled legislation.
- Local/municipal tax grants are underrepresented. I included a few examples but did not systematically catalogue all grants of taxing power to specific towns.
- The 1792 session (Volume 13, pp. 331-631) is the largest single session and includes a massive code revision. I focused on the tax-specific chapters but may have missed tax provisions embedded in other codification acts.

### 2. Text Access
- The vagenweb transcriptions vary in completeness. Some pages include full statutory text; others provide only titles and brief excerpts.
- For the full_text_excerpt field in the CSV, I provided the best available text from the transcriptions. Many excerpts are summaries rather than verbatim quotes.
- The terminology_quote field is based on language found in titles and available text excerpts. It should be verified against full original text.

### 3. Coding Subjectivity
- The tax_base_type classification requires judgment, especially for:
  - License fees: Are these taxes on an *activity* (operating a tavern) or on a *status* (being a tavern-keeper)? I generally coded them as ACTIVITY_LICENSE, but a case can be made for STATUS.
  - Document taxes: Are these taxes on a *transaction* (filing a deed) or on a *status* (owning property that requires recording)? I coded them as TRANSACTION_TRANSFER.
  - Professional taxes: These are clearly STATUS_FACULTY (tax on being a lawyer/doctor), but the line between a "professional tax" and a "license fee" is blurry.

### 4. Temporal Coverage
- The dataset covers 1779-1792, which corresponds to Hening's Volumes 10-13. This period brackets the Constitutional Convention (1787) and ratification (1788).
- Earlier Virginia tax legislation (pre-1779) is in Volumes 1-9 and was not examined. Colonial Virginia had extensive experience with land taxes, poll taxes, and tobacco duties that likely established the terminological conventions found in 1779-1792.
- Post-1792 legislation (Shepherd's Continuation) was not examined but would be relevant for testing whether terminology shifted after the Constitution's ratification.

### 5. Interpretive Caution
- Finding that Virginia distinguished "taxes" from "duties" does not by itself prove that the Framers intended "direct taxes" in the Constitution to map onto Virginia's "taxes" category. It is *evidence* consistent with Calabresi's theory but not *proof*.
- Other states' terminology could differ, and the Constitutional Convention debates are a separate (and essential) body of evidence.
- Virginia's terminology may have been influenced by British fiscal vocabulary rather than reflecting an indigenous American understanding of "direct" vs. "indirect" taxation.

## Recommendations for Verification

1. **Access full facsimile scans** of Hening's Volumes 10-13 via HathiTrust or Internet Archive to verify:
   - Exact page citations
   - Full text of key acts (especially the 10 priority acts listed in the analysis)
   - Whether any tax acts were missed

2. **Check the indices** at the back of each Hening's volume for "tax," "duty," "revenue," and related terms to confirm completeness

3. **Cross-reference** with the Library of Virginia's "Specific Tax Records" collection, which documents administrative implementation of these statutes

4. **Consult secondary literature** on Virginia fiscal history, particularly:
   - Robert A. Becker, *Revolution, Reform, and the Politics of American Taxation, 1763-1783* (1980)
   - Roger H. Brown, *Redeeming the Republic: Federalists, Taxation, and the Origins of the Constitution* (1993)
   - Relevant chapters in Richard R. Beeman, *The Old Dominion and the New Nation, 1788-1801* (1972)

5. **Expand the analysis** to Massachusetts, Pennsylvania, South Carolina, and New York for comparative testing of Calabresi's theory
