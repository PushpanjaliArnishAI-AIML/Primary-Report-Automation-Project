# Template mapping

How the app decides which Word template fills a given case.

Everything below is implemented in [`company-template-map.js`](company-template-map.js). All name, claim-type and client-type comparisons are **case-insensitive** and whitespace-collapsed, so `"  TATA   AIG General Insurance Company "` matches `tata aig general insurance company`.

## Inputs

Six signals drive the decision. All come from the health-details API response and are flattened by `normalize-case-response.js`.

| Signal | Flattened field | API source |
|---|---|---|
| Claim type | `claim_type` | `data.ClaimType.name` |
| Sub claim type | `sub_claim_type` | `data.SubClaimType.name` |
| Insurance company | `name_of_insurance_company` | `data.InsuranceCompany.client_name`, falling back to `data.ClientCompany.client_name` |
| Client type | `client_type` | `data.ClientType.name` — `Insurance Company` or `TPA` |
| Client company | `case_assigned_by` | `data.ClientCompany.client_name` |
| Claim amount | `claim_amount` | `data.CaseDetails.claim_amount` |

One more signal is read straight off the raw response rather than the flattened output: `data.remark_comment`, used only for the Niva Bupa split.

> **Sub claim type does not affect routing.** It is recorded in the   JSON and in `summary.xlsx` for reference only. The parent claim type already covers its children — a Reimbursement case is RI whatever its sub type. Matching on the sub type would misroute, because sub-type names are not unique to one family: Cashless cases carry the sub type `Intimation`, which also exists under Reimbursement.

## Step 1 — Claim type picks the family

The claim type decides which folder the template comes from. Nothing else is considered at this stage.

| Family | Folder | Default template |
|---|---|---|
| **RI** (Reimbursement) | `report_template/RI_TEMPLATE/` | `Standard.docx` |
| **PA** (Personal Accident) | `report_template/PA_TEMPLATE/` | `Health_PA.docx` |

**Accepted as RI** — `Reimbursement`, `Audit Case`, `Bank Affinity`, `Bill Verification`, `Corona Rakshak`, `Death`, `Domiciliary`, `EMI Protection`, `HDC- Hospital Daily Cash`, `Intimation`, `Loss Of Job`, `Medical Bill Verification`, `Offline Reimbursement`, `Post Facto`, `Pre- Post Hospitalization`, `Spot Verification`, `Travel Claim`, plus the Disability group below

**Accepted as PA** — `Personal Accident`, `Accidental Hospitalization`, `Death Accidental`, `MPA`, `Workmen Compensation`

**Disability and Critical Illness — RI, and always `Standard`.** `Critical Illness`, `Disability`, `PTD _ Permanent Total Disability`, `TPBI -Total and Permanent Disability Benefit Insurance`, `TTD _ Temporary Total Disability` and `TTD -Temporary Total Disability` resolve to RI, but unlike every other claim type they pin the template: the insurer and TPA are ignored and the report always uses `Standard.docx`. See step 3 below.

Both TTD spellings are listed deliberately — they differ only in `_` versus `-`, which the normalizer does not fold away, and real cases use each.

Sub-type labels appear in these lists because the portal sometimes promotes one into the parent slot — `Offline Reimbursement` exists as both sub type 115 under Reimbursement and parent claim type 120.

**Anything else fails the row.** No report is produced, the batch continues, and `summary.xlsx` records `Unsupported claim type: X`. Currently that means:

| Claim type | Why it fails |
|---|---|
| `Cashless` | No template set of its own |
| `Virtual Investigation` | Ambiguous: exists under both Reimbursement (120) and Personal Accident (133), so the label alone cannot identify a family |
| *(missing)* | Reported as `Claim Type is missing from the case response.` |

## Step 2 — Personal Accident routing

PA is flat: the insurance company alone picks the template. Client type, client company, claim amount and remarks are all ignored.

| Insurance company | Template |
|---|---|
| IndusInd General Insurance | `IndusInd_General_PA` |
| Manipal Cigna Health Insurance Company Limited | `Manipal_Manipal_PA` |
| Niva Bupa Health Insurance Company Limited | `Niva_Bupa_PA` |
| SBI General Insurance Company Limited | `SBI_PA` |
| TATA AIG General Insurance Company | `TATA_PA` |
| *anything else* | `Health_PA` |

## Step 3 — Reimbursement routing

RI is a precedence ladder. The **first** rule that matches wins.

### 3a. Disability and Critical Illness — always Standard

Checked before everything else in the RI path. If the claim type is in this pinned group, the template is `Standard` — the insurance company, client type and client company are not consulted at all. This is the only claim type that pins its own template.

So `Disability` + TATA AIG gives `Standard`, not `tata_aig`; `Critical Illness` + Bajaj under Medi Assist gives `Standard`, not `medi-Bajaj`; and the same holds under Family Health Plan.

### 3b. TPA + Medi Assist

When client type is `TPA` **and** client company is `Medi Assist Insurance TPA Private Limited`, the insurance company picks a `medi-*` template.

| Insurance company | Template |
|---|---|
| Aditya Birla Health Insurance Co. Limited | `medi-Aditya_Birla_Health` |
| Bajaj General Insurance Company Limited | `medi-Bajaj` |
| Care Health Insurance Limited | `medi-Care_Health` |
| Chola MS General Insurance | `medi-Chola_MS` |
| Future Generali Health Insurance | `medi-Future_Generali_Health` |
| GO Digit General Insurance Limited | `medi-Go_Digit` |
| HDFC ERGO General Insurance Company Limited | `medi-HDFC` |
| ICICI Lombard General Insurance Company Limited | `medi-ICICI_Lombard` |
| Iffco Tokio General Insurance Company Limited | `medi-IFFCO` |
| IndusInd General Insurance | `medi-IndusInd` |
| Magma HDI | `medi-Magma_HDI` |
| Manipal Cigna Health Insurance Company Limited | `medi-Manipal_Cigna` |
| National Insurance Company Limited | `NATIONAL_INSURANCE_COMPANY` |
| Niva Bupa Health Insurance Company Limited | `medi-NIVA_Bupa_Health` |
| Royal Sundaram General Insurance Co. Limited | `medi-Royal` |
| TATA AIG General Insurance Company | `medi-TATA_AIG` |
| The New India Assurance Company Limited | `NEW_INDIA_ASSURANCE_LTD` |
| The Oriental Insurance Private Limited | `THE_ORIENTAL_INSURANCE_CO_LTD` |
| United India Insurance Company Limited | *claim-amount split, see 3d* |
| Universal Sompo General Insurance Company Limited | `medi-Universal_Sompo` |
| Zurich Kotak General Insurance Company India Limited | `medi-Zurich_Kotak` |
| *anything else* | `Standard` |

Four of these have no `medi-` form of their own and reuse the direct-insurer template.

United India is the one insurer whose template depends on more than its name: under Medi Assist it still splits by claim amount exactly as in 3d.

An unlisted insurer under Medi Assist goes to `Standard` — it does **not** fall through to the insurer map in 3f.

### 3c. TPA + Family Health Plan

Client type `TPA` and client company `Family Health Plan Insurance TPA Limited`:

| Insurance company | Template |
|---|---|
| The Oriental Insurance Private Limited | `FHPL_OIC` |
| *anything else* | `Standard` |

This branch is terminal. An insurer that has its own template elsewhere does **not** get it here — under Family Health Plan, Acko gets `Standard` rather than `Acko`, United India gets `Standard` rather than its amount split, and Niva Bupa gets `Standard` rather than its remark split.

### 3d. United India — split by claim amount

Insurance company `United India Insurance Company Limited`:

| Claim amount | Template |
|---|---|
| Below ₹1,00,000 | `UIIC_Investigation_Below_1lakh` |
| ₹1,00,000 or above | `UIIC_Investigation_Above_1lakh_Jast` |
| Missing or unparseable | `UIIC_Investigation_Above_1lakh_Jast` |

Exactly ₹1,00,000 counts as "above". A missing amount also resolves to "above".

### 3e. Niva Bupa — split by remark

Insurance company `Niva Bupa Health Insurance Company Limited`:

| `remark_comment` | Template |
|---|---|
| Contains `navigator` anywhere | `Niva_Navigator` |
| Anything else, or empty | `Niva_Bupa_Mail` |

### 3f. Insurance company map

| Insurance company | Template |
|---|---|
| Acko General Insurance Limited | `Acko` |
| Future Generali Health Insurance | `Future` |
| Iffco Tokio General Insurance Company Limited | `ITGI` |
| Manipal Cigna Health Insurance Company Limited | `Manipal` |
| National Insurance Company Limited | `NATIONAL_INSURANCE_COMPANY` |
| SBI General Insurance Company Limited | `sbi_new_format` |
| TATA AIG General Insurance Company | `tata_aig` |
| The New India Assurance Company Limited | `NEW_INDIA_ASSURANCE_LTD` |
| The Oriental Insurance Private Limited | `THE_ORIENTAL_INSURANCE_CO_LTD` |
| *anything else* | `Standard` |

## Step 4 — Missing-file fallback

Once a template is chosen, the app checks the file exists in the family's folder, trying `<name>.docx` then `<name>_template.docx`.

If it is missing, the family default is used instead — `Standard.docx` for RI, `Health_PA.docx` for PA — and `summary.xlsx` marks **Standard Fallback Used = Yes**. A case never fails merely because its preferred template is absent.

Watch that column after adding or renaming any template: a silent fallback is the usual symptom of a filename that no longer matches the map.

## Worked examples

| Claim type | Client type | Client company | Insurance company | Template |
|---|---|---|---|---|
| Reimbursement | Insurance Company | Acko General Insurance Limited | Acko General Insurance Limited | `RI/Acko` |
| Offline Reimbursement | Insurance Company | Care Health Insurance Limited | Care Health Insurance Limited | `RI/Standard` |
| Reimbursement | TPA | Medi Assist Insurance TPA Private Limited | Care Health Insurance Limited | `RI/medi-Care_Health` |
| Reimbursement | TPA | Medi Assist Insurance TPA Private Limited | Star Health Insurance | `RI/Standard` |
| Reimbursement | TPA | Medi Assist Insurance TPA Private Limited | The New India Assurance Company Limited | `RI/NEW_INDIA_ASSURANCE_LTD` |
| Reimbursement | TPA | Medi Assist Insurance TPA Private Limited | United India Insurance Company Limited, ₹50,000 | `RI/UIIC_Investigation_Below_1lakh` |
| Reimbursement | TPA | Family Health Plan Insurance TPA Limited | The Oriental Insurance Private Limited | `RI/FHPL_OIC` |
| Reimbursement | TPA | Family Health Plan Insurance TPA Limited | The New India Assurance Company Limited | `RI/Standard` |
| Reimbursement | TPA | Family Health Plan Insurance TPA Limited | Acko General Insurance Limited | `RI/Standard` |
| Reimbursement | Insurance Company | The Oriental Insurance Private Limited | The Oriental Insurance Private Limited | `RI/THE_ORIENTAL_INSURANCE_CO_LTD` |
| Reimbursement | Insurance Company | United India Insurance Company Limited | United India Insurance Company Limited, ₹50,000 | `RI/UIIC_Investigation_Below_1lakh` |
| Personal Accident | TPA | Medi Assist Insurance TPA Private Limited | IndusInd General Insurance | `PA/IndusInd_General_PA` |
| Personal Accident | Insurance Company | Care Health Insurance Limited | Care Health Insurance Limited | `PA/Health_PA` |
| Disability | Insurance Company | TATA AIG General Insurance Company | TATA AIG General Insurance Company | `RI/Standard` |
| Critical Illness | Insurance Company | Bajaj General Insurance Company Limited | Bajaj General Insurance Company Limited | `RI/Standard` |
| TTD -Temporary Total Disability | TPA | Medi Assist Insurance TPA Private Limited | Care Health Insurance Limited | `RI/Standard` |
| Cashless | *any* | *any* | *any* | **row fails** |

Note rows 3 and 8 together: IndusInd is mapped in both the Medi Assist map and the PA map. Because the claim-type family is decided first, a PA claim gets `IndusInd_General_PA` even under Medi Assist, while a Reimbursement claim gets `medi-IndusInd`.

## Known issues


**`sbi_new_format_old.docx`** sits in `RI_TEMPLATE/` but is not referenced by any mapping. It is a retired variant kept for comparison; move it to `Old_Template/` if that is the intent.

## Where templates live

```
report_template/
  RI_TEMPLATE/     Reimbursement templates, default Standard.docx
  PA_TEMPLATE/     Personal Accident templates, default Health_PA.docx
  Old_Template/    retired forms, never selected
```

### Regenerating the Niva Bupa Mail template

`RI_TEMPLATE/Niva_Bupa_Mail.docx` is generated, not hand-edited. The client's blank layout, `NIVA Formet New.docx` in the project root, is turned into the template by:

```
node tools/build-niva-template.js
```

The script finds each label by its text and inserts the matching `{{placeholder}}`. It stops with an error if the layout changed and a label is missing or ambiguous. Lab Name/Address and Radiology Name/Address use the first lab of each kind (`first_pathology_center_*`, `first_radiology_center_*`). `niva-template.test.js` renders the result. The previous version is kept at `Old_Template/Niva_Bupa_Mail_old.docx`. After regenerating, copy the file into `dist/win-unpacked/resources/report_template/RI_TEMPLATE/` or rebuild the installer.

Only `RI_TEMPLATE/` and `PA_TEMPLATE/` are searched at runtime. A template name in the map must exactly match its filename without the `.docx`, including case and underscores.
