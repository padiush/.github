# Padiush

**Ethnobotanical field research, from the interview to numbers you can publish.**

Design the instrument, record interviews in the field with no signal at all,
reconcile the names informants actually used against accepted taxonomy, and
compute the standard quantitative indices with their formulas cited.

Built for ethnobotany, with analysis that is field-agnostic — the same indices
serve ethnozoology and ethnomycology, which is where it is headed.

| Repository | What it is |
| --- | --- |
| **[platform](https://github.com/padiush/platform)** | The web application and the versioned capture API. Instrument designer, species catalog and taxonomic reconciliation, the quantitative indices, reports and exports. Laravel · Inertia · React. |
| **[companion](https://github.com/padiush/companion)** | The Android field-capture app. Records interviews entirely offline — answers, audio, photographs and location — into an encrypted on-device store, and syncs when connectivity returns. Expo · React Native. |

## Running it

A hosted instance is at **[padiushbio.com](https://padiushbio.com)**, and the
companion app is on Google Play.

You are free to run your own instead. Both repositories are **free software
under the [AGPL-3.0-or-later](https://www.gnu.org/licenses/agpl-3.0.html)**,
which is a deliberate choice rather than a default: a platform that asks
researchers to trust it with informants' interviews should let them read exactly
how that data is handled, and change it if their study needs something else.

## Citing it

Both repositories carry a `CITATION.cff`. A methods paper is in preparation; it
will be linked here and wired into the citation metadata when it is published.

---

Built in El Salvador by
[Mercedes Menéndez](https://orcid.org/0009-0007-8862-8618) and
[Rodrigo Arévalo](https://orcid.org/0009-0008-0614-1417).
