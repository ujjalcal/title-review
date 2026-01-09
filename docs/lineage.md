# Lineage Map (End-to-End)

## T0 — Inputs (Authoritative Sources)

| Dataset | Source |
|---------|--------|
| `Loan` | LOS / core MISMO / ULAD feed |
| `TitleCommitmentDocument` | Uploaded PDF + metadata |
| `SellingGuideRequirement` | Curated chunks from Selling Guide |

---

## T1 — Selling Guide → Rule Proposals

### Transform: `SellingGuideRequirement` → `RuleProposal`

**Logic:**
- Take requirement text
- Identify needed entities (Loan + TitleCommitmentStructured)
- Generate rule definition (inputs + logic + failure condition)
- Store as proposal (then activate)

**Output:** `RuleProposal`

**Keys:**
- `RuleProposal.requirement_id = SellingGuideRequirement.requirement_id`

---

## T2 — Parse Title Commitment PDF → Extracted Fields

### Transform: `TitleCommitmentDocument` → `TitleCommitmentExtract`

**Logic:**
- OCR / parser extracts key fields:
  - commitment_id
  - loan_policy_amount
  - owners_policy_amount
  - property address, date
- Add confidence per field

**Output:** `TitleCommitmentExtract`

**Keys:**
- `TitleCommitmentExtract.commitment_doc_id = TitleCommitmentDocument.commitment_doc_id`
- `TitleCommitmentExtract.loan_id = TitleCommitmentDocument.loan_id`

---

## T3 — Normalize Extract → Rule-Ready Structured Object

### Transform: `TitleCommitmentExtract` → `TitleCommitmentStructured`

**Logic:**
- Clean / standardize numeric amounts
- Enforce canonical field names
- Set status = ready
- (Optional) apply QC threshold on confidence

**Output:** `TitleCommitmentStructured`

**Keys:**
- `TitleCommitmentStructured.loan_id = TitleCommitmentExtract.loan_id`
- `TitleCommitmentStructured.commitment_id = TitleCommitmentExtract.commitment_id`

---

## T4 — Run Rules (Loan + Title Commitment)

### Transform: `Loan` + `TitleCommitmentStructured` + `RuleProposal(active)` → `RuleResult`

**Logic:**
- Join on `loan_id`
- For each active rule:
  - evaluate binary logic
  - capture evidence (values + delta)
  - set requires_human_review

**Outputs:**
- `RuleRun` (batch metadata)
- `RuleResult` (per loan per rule)

**Keys:**
- `RuleResult.rule_run_id = RuleRun.rule_run_id`
- `RuleResult.loan_id = Loan.loan_id`
- `RuleResult.commitment_id = TitleCommitmentStructured.commitment_id`
- `RuleResult.rule_id = RuleProposal.rule_id`

---

## OUTPUT A — Compliance Finding (Selling Guide)

### T5A — RuleResult → TitleComplianceException

### Transform: `RuleResult(FAIL only)` + `RuleProposal` + `SellingGuideRequirement` → `TitleComplianceException`

**Logic:**
- Filter only fails
- Bring in requirement text + category/severity
- Store an auditable exception row

**Output:** `TitleComplianceException`

**Keys:**
- `TitleComplianceException.loan_id = RuleResult.loan_id`
- `TitleComplianceException.commitment_id = RuleResult.commitment_id`
- `TitleComplianceException.rule_id = RuleResult.rule_id`
- `TitleComplianceException.rule_run_id = RuleResult.rule_run_id`
- `TitleComplianceException.requirement_id = RuleProposal.requirement_id`

---

## OUTPUT B — Operational Fix (Cure)

### T5B — ComplianceException → TitleCure

### Transform: `TitleComplianceException(open)` → `TitleCure`

**Logic:**
- Convert exception category → cure template
- Populate message_to_provider using evidence
- Link cure back to exception

**Output:** `TitleCure`

**Keys:**
- `TitleCure.linked_exception_id = TitleComplianceException.exception_id`
- `TitleCure.loan_id = TitleComplianceException.loan_id`
- `TitleCure.commitment_id = TitleComplianceException.commitment_id`

---

## (Optional) T6 — Feedback Loop / Closure

### T6A — Cure Resolution Updates Exception

### Transform: `TitleCure(status=resolved)` → `TitleComplianceException(status=closed)`

**Logic:**
- When revised commitment comes back and rule passes → auto close exception
- Else keep open and escalate

---

## Visual Summary

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                            T0 — INPUTS                                       │
├─────────────────────┬─────────────────────┬─────────────────────────────────┤
│        Loan         │ TitleCommitment     │   SellingGuideRequirement       │
│   (LOS/MISMO)       │    Document         │     (Selling Guide)             │
└─────────┬───────────┴──────────┬──────────┴────────────────┬────────────────┘
          │                      │                           │
          │                      ▼                           ▼
          │              ┌───────────────┐           ┌───────────────┐
          │              │      T2       │           │      T1       │
          │              │   PDF Parse   │           │  Rule Create  │
          │              └───────┬───────┘           └───────┬───────┘
          │                      ▼                           │
          │          ┌─────────────────────┐                 │
          │          │ TitleCommitment     │                 │
          │          │     Extract         │                 │
          │          └──────────┬──────────┘                 │
          │                     │                            │
          │                     ▼                            │
          │             ┌───────────────┐                    │
          │             │      T3       │                    │
          │             │   Normalize   │                    │
          │             └───────┬───────┘                    │
          │                     ▼                            │
          │          ┌─────────────────────┐         ┌───────┴───────┐
          │          │ TitleCommitment     │         │ RuleProposal  │
          │          │   Structured        │         │   (active)    │
          │          └──────────┬──────────┘         └───────┬───────┘
          │                     │                            │
          └─────────────────────┼────────────────────────────┘
                                ▼
                        ┌───────────────┐
                        │      T4       │
                        │  Rule Engine  │
                        └───────┬───────┘
                                │
              ┌─────────────────┼─────────────────┐
              ▼                 ▼                 ▼
       ┌──────────┐      ┌──────────┐      ┌──────────┐
       │ RuleRun  │      │RuleResult│      │RuleResult│
       │ (batch)  │      │  (PASS)  │      │  (FAIL)  │
       └──────────┘      └──────────┘      └────┬─────┘
                                                │
                                                ▼
                                        ┌───────────────┐
                                        │     T5A       │
                                        │  Exception    │
                                        └───────┬───────┘
                                                │
                                                ▼
                                   ┌────────────────────────┐
                                   │ TitleCompliance        │
                                   │     Exception          │
                                   └───────────┬────────────┘
                                               │
                                               ▼
                                       ┌───────────────┐
                                       │     T5B       │
                                       │  Cure Gen     │
                                       └───────┬───────┘
                                               │
                                               ▼
                                      ┌─────────────────┐
                                      │   TitleCure     │
                                      └─────────────────┘
```

---

## One-line Summary

**Loan + Parsed Title Commitment → RuleResult → TitleComplianceException → TitleCure**
