# v0.9 customer-problem framing: the supervisor of agent-made changes

**Status:** Draft 0.1 (2026-11-29)
**Inputs:** [ROADMAP v0.9](../../../ROADMAP.md#v09--contextual-architecture-intelligence-integration-proposed)
("customer problem first"), the [product doctrine](../../product-doctrine-and-strategic-direction.md)
§2 and §8, the [team-scoped contract change experiment](team-scoped-contract-change-experiment.md)
(#686), the [v0.8 showcase value qualification result](v08-showcase-value-qualification-result.md)
(#658), the [AIP × Glamorous Toolkit reference experiment](../../reference-integrations/glamorous-toolkit/0.8.0/README.md),
and the [research landscape](../../landscape.md).
**Output:** an input to the v0.9 decision. It does not set it.

This record names one customer role, one problem, one decision and one workflow for v0.9. It is a
hypothesis. A target customer must confirm it. It changes nothing in AIP and implies no AIP release.

## 1. Problem

> A supervisor must approve or reject an agent-generated cross-boundary change plan without knowing
> the complete system. The plan contains architectural claims whose evidence, authority and
> limitations are difficult to assess from the plan alone. The supervisor needs to distinguish
> supported claims from unresolved assumptions before approving the change.

This is a customer-problem hypothesis, not a customer finding. It maps to H1 (doctrine §8):
comprehension, decision quality, unsupported claims and investigation effort.

## 2. Role, decision and workflow

**Role:** an architect or senior engineer who supervises the plans that coding agents make for
changes across team or Bounded Context boundaries. The supervisor does not know the whole system.

The role has two grounds:

- the doctrine §2 driver: agents do migration work and change many components quickly, across team
  boundaries;
- the [middle loop](../../landscape.md#annie-vella--the-middle-loop-and-supervisory-engineering):
  engineers direct and evaluate AI output, and automation can weaken their comprehension of what
  a change means.

**Decision:** accept the plan, accept it with conditions, or reject it. The supervisor also decides
which binding claims of the plan are supported, and what must be investigated before the change
ships. This is the decision of #686 Part B (§1 and §6 there).

**Workflow:**

1. The agent plans the change and cites its evidence.
2. The supervisor reviews the plan.
3. The supervisor decides and states the conditions.
4. The plan goes back to the agent or to the teams.

Contextual tooling enters at step 2 only. It helps the supervisor inspect the binding claims and
their evidence. AIP stays the source of the qualified claims. The agent does not become a source
of AIP knowledge (doctrine §6, rule 7). The tool may shape the question and the view, but not the
evidence, qualification, provenance or claim meaning
([AIP anchor](../../landscape.md#aip-anchor) of the research landscape).

## 3. Outcomes

Three outcomes are kept apart:

| Outcome | Question |
|---|---|
| Claim assessment | Can the supervisor correctly judge the claims that are already in the plan? |
| Situational awareness | Can the supervisor identify consequential gaps or questions that the plan failed to surface? |
| Decision quality | Do those findings change the approval, the rejection or the conditions? |

#686 Part B measures claim assessment only. Its packet holds only the evidence that the plan cites,
so it cannot reveal a consumer or an owner that the plan omits (§6.3 there).

Rule for a later experiment: its specification states whether reviewers may investigate beyond the
cited evidence. If they may, it judges each new finding against a reference that was established
independently of the reviews.

Effort is the minutes per review. A view that makes the supervisor rebuild the problem does not meet
the comprehension criterion of doctrine §8.

## 4. Comparison arms

Two variables exist: whether the agent used AIP to make the plan, and what the supervisor reviews
the plan with.

| Arm | Plan | Supervisor reviews with |
|---|---|---|
| R0 | made by the agent without AIP | the text packet (#686 Part B, T−) |
| R1 | the R0 plan, frozen | a contextual tool without AIP |
| R2 | the same frozen plan as R1 | the same contextual tool with AIP |
| R3 | made by the agent with AIP | the text packet (#686 Part B, T+) |

| Comparison | Question |
|---|---|
| R0 vs R3 | Does agent-side AIP improve the plan's reviewability? |
| R0 vs R1 | Does contextual tooling improve the review of the same plan without AIP? |
| R1 vs R2 | Does AIP improve the review with the same tool and the same plan? |
| R3 vs R2 | Is supervisor-side tooling useful beyond a plan that was made with AIP? |

Rules:

- R1 and R2 use the same frozen plan and the same baseline evidence. Only the availability of
  AIP-qualified information differs.
- R0 vs R1 uses the R0 plan.
- R0 vs R3 and R3 vs R2 compare different plans. They are not controlled estimates of an effect on
  the review side, and a result says so.

#686 Part B covers R0 vs R3.

## 5. Scenarios

Sokol111 is the repeatable starting scenario: first the #686 contract-change task, then the v0.8
migration wave 1. Sokol111 cannot show owner effort (H2) or real coordination cost.

## 6. Tool selection criteria

This record does not select a tool. The selection records two separate assessments:

- **Product suitability (decides):** does the tool help a supervisor understand and challenge a
  plan within the review workflow and its time limit?
- **Integration feasibility (cost):** can the tool show binding claims with their AIP evidence and
  qualification unchanged, drill down at the answer's snapshot, and keep AIP read-only? How much
  integration work does it need?

Existing integration work is feasibility evidence, not proof of usefulness. Glamorous Toolkit
(moldable inspection, with a reference integration) and
[Unblocked](../../landscape.md#unblocked--cross-source-engineering-context) (cross-source
engineering context) are candidates. Neither is mandatory.

## 7. Out of scope

- owner effort (H2) and real coordination cost: they need a target customer;
- a customer pilot;
- any change to AIP;
- the v0.9 release decision: the ROADMAP allows a release only for material AIP-side work.

## 8. Next steps

1. #686 Part B gives the first evidence for R0 vs R3, for claim assessment only.
2. The owner selects the tool against §6.
3. A short experiment specification for R1 and R2 states its information-access and scoring
   boundaries (§3).

## 9. Decisions

| # | Decision | Source |
|---|---|---|
| F1 | The role, the decision and the problem hypothesis (§1, §2) | owner, 2026-11-29 |
| F2 | An `evaluation/` record; no AIP release implied | owner, 2026-11-29 |
| F3 | Written before #686 Part B; Part B is the first probe | owner, 2026-11-29 |
| F4 | The arms R0–R3, the comparisons and the same-plan rule for R1 and R2 (§4) | owner review, 2026-11-29 |
| F5 | The three outcomes and the access and reference rule (§3) | owner review, 2026-11-29 |
| F6 | Tool selection: suitability decides, feasibility is the cost (§6) | owner review, 2026-11-29 |
