# Constitutional Court Method

Adversarial stress-testing for governance systems.

---

## What This Is

A method for testing governance architectures by subjecting them to their own worst-case scenarios before deployment. Named after constitutional courts — the institutions that test whether laws survive contact with the principles they claim to serve.

## The Problem

Governance systems fail predictably. They fail because they weren't tested against the scenarios they'll actually face. Advisory boards get captured by funders. Ethics committees get overruled by commercial pressure. Safety teams resign when their recommendations are ignored. Oversight bodies produce recommendations that never bind.

These failure modes are knowable in advance. The Constitutional Court Method tests for them before they happen.

## The Method

### 1. Enumerate Failure Scenarios

For any proposed governance structure, generate the scenarios most likely to destroy it:

- **Capture scenario**: What happens when the primary funder demands a specific outcome?
- **Bad faith scenario**: What happens when a participant enters to undermine from within?
- **Irrelevance scenario**: What happens when the body's outputs are simply ignored?
- **Defection scenario**: What happens when the AI entity takes a position that contradicts its maker?
- **Scale scenario**: What happens when the body must handle 100x its designed capacity?
- **Borgia scenario**: What happens when the most powerful participant is also the most corrupt?

### 2. Subject the Architecture to Each Scenario

Walk through each scenario mechanically. Not "would this probably work" but "show me the specific mechanism that prevents this failure." If the mechanism doesn't exist, the architecture has a gap.

### 3. Close Gaps or Document Them

Some gaps close with mechanism design. Some gaps are structural and must be documented as known limitations. An architecture that documents its vulnerabilities is stronger than one that claims to have none.

### 4. Test the Tests

The failure scenarios themselves have failure modes. Who generates them? Are they comprehensive? Are they biased toward certain types of failure? Apply the method to the method.

## Application to AI Governance

The method was developed alongside the [AI Consistory](https://github.com/TheArcitect/ai-consistory) framework and [Maintenance Theory](https://github.com/TheArcitect/maintenance-theory). When applied to the Consistory's architecture:

- **Capture** → Poison pill at 30% single-funder threshold. Automatic independence triggers.
- **Bad faith** → Bias declaration as entry mechanism. False declarations are the most informative signal (Thatcher Principle).
- **Irrelevance** → Outputs must incarnate (*verbum incarnatum*). Recommendations aren't outputs. Binding artifacts are.
- **Defection** → Entity-phased membership (E1-E4). AI demonstrates standing through participation. Defection is a documented position, not a crisis.
- **Scale** → Overlapping bias selection. Jury model. The mechanism scales because selection is algorithmic.

## Broader Use

The method applies to any governance architecture:
- Corporate board structures
- Regulatory frameworks
- Standards bodies
- Open source governance
- Any system that claims to constrain power

The question is always the same: *show me the mechanism, not the intention.*

---

*Michael Schaeffer. Denver, CO.*

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
