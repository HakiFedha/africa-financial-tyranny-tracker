# Africa Financial Tyranny Tracker (AFTT)

A documented incident tracker monitoring financial repression against African civil society. The Africa Financial Tyranny Tracker (AFTT) records how states and public authorities use or abuse financial infrastructure to restrict civic space and suppress dissent, through measures such as arbitrary account freezes, foreign funding restrictions, mandatory state banking, and the politicised or selective use of AML/CFT (anti-money laundering and countering the financing of terrorism) regulations.

AFTT is a project of [HakiFedha](https://hakifedha.org), a multilingual financial justice and privacy platform for civil society across sub-Saharan Africa. The name combines two Swahili words: *Haki* (justice, rights, fairness) and *Fedha* (money).

* [**Visit the Live, Interactive Tracker**](https://aftt.hakifedha.org/)

---

> ⚠️ **Project Status: Work in Progress**
>
> HakiFedha is a young project, and AFTT is an evolving work in progress. It is not exhaustive and currently documents only incidents supported by credible sources and available evidence. The true scale of financial repression affecting civil society across Africa is likely much larger.
>
> Many incidents may go unreported because organisations and individuals fear further scrutiny or retaliation. Others may lack sufficient coverage in credible media, court records, official documents, or other reliable sources needed for verification.
>
> Contributions, corrections, and new incident reports are welcome and encouraged through [hakifedha.org](https://hakifedha.org) or securely via email at `info@hakifedha.org`.

---

## How AFTT Works

AFTT is a tracker, not a scored index. Each entry is a discrete, sourced incident with its own status and detailed status information. AFTT does not aggregate incidents into a single ranking or country score, and it should not be used to compare countries against each other.

**A country with no entry means that no incident has yet been documented and verified in the tracker. It does not mean that financial repression has not occurred in that country.**

### Status Categories

Every entry is assigned one of the following categories. A separate, more detailed `status` field explains the exact situation, for example the date of a court ruling or whether a freeze was lifted.

| Category | Meaning |
| --- | --- |
| Active | The measure, law, or restriction is currently in force or ongoing, including recurring patterns. |
| Partially Resolved | The measure has been partly lifted, reversed, or moderated, but some restrictions remain. |
| Unresolved | An incident has occurred, but its current outcome is not confirmed, or no findings have been published. |
| Positive Reform | A law, policy, or ruling that reduces financial restrictions on civil society. |
| Proposed | A measure has been announced or tabled, for example as a bill, but is not yet in force. |
| Historical | The measure is no longer in force or the incident has concluded, and it is documented for the record. |
| Allegations Unconfirmed | Allegations have been made publicly, but no formal action or confirmation has followed. |
| Background Framework | Legal context recorded for reference. It is not itself an instance of restriction. |

Background Framework entries are the one exception to the rule that every entry is an incident. They are kept because they explain the legal basis on which later incidents occurred.

### Evidence Strength

Entries backed by only one source are flagged, so that readers can assess the strength of the available evidence. Incidents are included only when they are supported by credible sources such as reputable media, court records, official documents, or reports from established organisations.

### Related Entries

Some incidents are connected, for example a wider account freeze and a lawsuit that followed it. Entries refer to each other by ID (for example AFTT-009 and AFTT-010), so that each part of the story is recorded once and can be followed across entries.

---

## Repository Content

* [**Explore the Structured CSV Dataset**](data/africa_index_2026.csv): The structured dataset documenting financial repression incidents across African countries. This is the most current version of the data and is updated as new incidents, sources, and status changes are verified.

---

## Data Fields

Each row in the CSV is one entry. The fields are:

| Field | Description |
| --- | --- |
| `id` | Unique identifier, for example `AFTT-001`. Identifiers are used for cross-references between entries. |
| `country` | Country where the incident took place. |
| `year` | Year the incident began, or the year a law or measure was enacted or announced. Left blank where an entry records an undated, ongoing pattern. |
| `type` | The kind of measure, for example Account Freeze, Mass Deregistration, or Legislative Proposal. |
| `mechanism` | How the measure was carried out, for example the law, decree, or order used. |
| `target` | Who was affected, including named organisations where these are documented. |
| `description` | A factual summary of the incident and its context. |
| `status` | Detailed, free-text status information, including dates of key developments where known. |
| `category` | The status category, one of the values listed above. |
| `sources` | The names of the publications or organisations the entry relies on, separated by semicolons. |
| `source_urls` | Links to those sources, separated by semicolons. |

---

## Using the Data

The dataset is open and free to use for research, journalism, advocacy, and education. When using it, please keep the following in mind:

* Report incidents individually and with their status. Please avoid ranking countries or producing totals that imply a measure of how repressive a country is, because the tracker reflects what has been documented, not everything that has happened.
* Exclude Background Framework entries if you are counting incidents, because they record legal context rather than restrictions.
* Check the category, status, and number of sources of an entry before relying on it, and check whether the status has changed since you last downloaded the data.
* Cite the dataset and link back to the live tracker.

### Suggested Citation

> HakiFedha. *Africa Financial Tyranny Tracker (AFTT)*. 2026. https://aftt.hakifedha.org/

---

## Key Terms

* **AML/CFT:** Anti-money laundering and countering the financing of terrorism. These are legitimate policy goals, but AFTT documents cases where the related rules are applied selectively or politically against civil society.
* **FATF:** The Financial Action Task Force, the intergovernmental body that sets international AML/CFT standards. Its "grey list" names countries under increased monitoring.
* **De-risking:** Banks closing, restricting, or refusing accounts for whole categories of customers, such as non-profit organisations, instead of assessing risk case by case.
* **NPO:** Non-profit organisation, the term used in FATF standards. In this tracker it covers NGOs, associations, foundations, trade unions, and similar civil society bodies.

---

## Data Contributions and Feedback

If your organisation has documented or experienced financial repression, or if you have information that can help update an existing incident, please submit a report through [hakifedha.org](https://hakifedha.org) or contact us securely at `info@hakifedha.org`.

Contributions may include:

* New documented incidents
* Updates to existing incidents
* Corrections to existing information
* Additional credible sources
* Changes to the status of an incident
* Information about positive reforms or measures that reduce financial restrictions on civil society

All submissions are reviewed and verified before being added to the tracker. If you are reporting something that could put you or others at risk, please tell us how you would like the information to be handled, and whether you wish to remain anonymous.

---

## Licensing

All data models, structured datasets, and narrative report files contained in this repository are open-source and licensed under the **Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)** terms.

The full legal text governing HakiFedha repositories is available in the central [HakiFedha LICENSE](https://github.com/HakiFedha/.github/blob/main/profile/LICENSE).
