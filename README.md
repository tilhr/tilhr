# Tyler Rodgers

Tyler works on critical infrastructure in Texas. Outside work, Tyler builds Barndoor and publishes independent research on infrastructure reliability and automation.

**Start here:** [Before the Alarm](https://github.com/tilhr/research-and-case-studies/blob/main/before-the-alarm.md) · [buprint Sync replay](https://github.com/tilhr/buprint-sync/tree/e9ad988d410a29d71325c5c59c064d6fb2ce1952#try-a-complete-review) · [Barndoor recovery demo](https://github.com/tilhr/research-and-case-studies#runnable-example-recovery-evidence)

### Selected work

**Research and Case Studies**  
**Claim:** An alert is useful only if it leaves time to act and verify. **Evidence:** [Before the Alarm](https://github.com/tilhr/research-and-case-studies/blob/main/before-the-alarm.md) explains how to reason about that time. **Limit:** The proposed Haystack experiment has not been run.

**buprint Sync**  
**Claim:** Imported observations don't change inventory without operator approval. **Evidence:** [Reproducible SQLite replay](https://github.com/tilhr/buprint-sync/tree/e9ad988d410a29d71325c5c59c064d6fb2ce1952#try-a-complete-review). **Limit:** Live Windows qualification of the public build is pending.

**Haystack**  
**Claim:** A Discord app for simulated trading, with no real orders. **Evidence:** [User guide](https://tilhr.github.io/haystack/) and [documentation checks](https://github.com/tilhr/haystack/blob/main/.github/workflows/validate.yml). **Limit:** The public repository doesn't include the application backend.

## Barndoor

Barndoor is an independent reliability project. Public examples show how service health is checked, how releases are verified, and what evidence is required before declaring recovery.

<a name="reliability-decisions-across-a-monitoring-platform"></a>

### Service health and verified recovery

**Claim:** Recovery should not be declared on the strength of a backup alone. **Evidence:** [Run the synthetic recovery example](https://github.com/tilhr/research-and-case-studies#runnable-example-recovery-evidence) to see fresh, stale, and missing restore evidence handled differently. **Limit:** The example tests a decision rule with invented records; it does not test recovery on the live system.

<a name="change-management-on-a-shared-public-host"></a>

### Verifying a Public Web Release

The [health-check case in Before the Alarm](https://github.com/tilhr/research-and-case-studies/blob/main/before-the-alarm.md) explains why checking what visitors receive and verifying the exact deployment revision answer different questions.

<a name="human-review-for-ai-assisted-operations"></a>

### Traceable search for engineering decisions

[Before the Alarm](https://github.com/tilhr/research-and-case-studies/blob/main/before-the-alarm.md) also discusses how conflicting evidence and human approval should constrain automation.

[LinkedIn](https://www.linkedin.com/in/tilhr/)
