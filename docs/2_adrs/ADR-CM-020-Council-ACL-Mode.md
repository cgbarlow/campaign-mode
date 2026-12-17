# ADR-CM-020: Council ACL Mode

| Field | Value |
|-------|-------|
| **Decision ID** | ADR-CM-020 |
| **Type** | Standard ADR |
| **Initiative** | Campaign Mode |
| **Proposed By** | Chris Barlow |
| **Date** | 2026-12-18 |
| **Status** | Accepted |

---

## WH(Y) Decision Statement

**In the context of** the Council producing six free-form animal perspectives and a Simon synthesis that the user then acts on, pastes into papers, or hands to Gandalf for quest framing,

**facing** the problem that hunches, forecasts and observations read the same in prose, so a Cat guess or a Puppy hope can harden into "the Council found" by the time it reaches a decision, and synthesis quietly averages away real disagreements,

**we decided for** an opt-in ACL mode, triggered when the user mentions ACL, that converts the user's brief to ACL, has every animal report as labelled and attributed ACL lines, has Simon write an ACL handoff that keeps conflicts visible and never strengthens a claim, and checks the synthesis against the animal reports,

**and neglected** (a) making ACL the default (it costs the animals some voice, and most councils are exploratory), (b) post-processing the finished report only (the brief and the animals' reasoning would still blur fact and guess), (c) a separate `/council-acl` command (a second command to keep in sync with `/council`),

**to achieve** Council output where the user can see at a glance what an animal saw, what it assumed and what it predicted, with disagreements preserved for the user to decide,

**accepting that** ACL mode is terser and less in-character, it depends on the `acl` skill for the full rules and checker (with embedded Quick start rules as a fallback), and the checker compares text, not meaning, so a meaning review is still required.
