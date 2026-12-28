# Example Workflow — Browser Audio Troubleshooting

**Scenario:** A fictional SaaS customer reports problems hearing audio during a browser-based call.  
**Goal:** Gather decisive information, avoid unsupported root-cause claims, and produce a verified next step or a structured escalation.

This is a generic illustrative workflow, not a diagnosis of any real platform.

## 1. Scope

Use this example for audio playback symptoms in a browser-based call. Do not apply it automatically to unrelated call routing, spam designation, billing, or account access cases.

## 2. Intake

Collect, when relevant:

- **Customer report:** exact wording of the symptom.
- **Direction of failure:** cannot hear the other party, other party cannot hear customer, both, or intermittent.
- **Environment:** operating system, browser, and audio devices selected.
- **Timing:** first occurrence, frequency, affected sessions.
- **Reproducibility:** whether the symptom appears on one device/browser or several.
- **Checks already performed:** only confirmed outcomes, not presumed successful tests.
- **Authorized evidence:** error messages, visible device selections, or logs provided for this fictional exercise.

Do not request passwords, authentication tokens, or unnecessary personal information.

## 3. Internal assessment rules

1. State the observed and reported facts separately.
2. Identify missing details that change the recommended next test.
3. Generate possibilities as hypotheses, not conclusions.
4. Prefer low-risk, reversible checks first.
5. Do not infer that network conditions, a third-party provider, or the SaaS platform caused the problem without evidence.
6. If the observed issue appears broader than this workflow, route it for human review.

## 4. Worked fictional example

**Input**

> “During a call I could hear the other person, but they could not hear me. I'm on a laptop in a browser. I haven't checked which microphone is selected.”

**Internal assessment (not customer-facing)**

- **Reported:** outgoing microphone audio was not received; incoming audio was audible.
- **Known environment:** browser on a laptop; no device or permission details supplied.
- **Unknown:** selected microphone, microphone permission, whether the microphone works in another application.
- **Hypotheses:** wrong microphone selection or denied permission, among other possibilities. No root cause is established.
- **Next step:** request the selected input device and microphone permission status; follow verified product instructions if available.

**Customer-facing draft (separate deliverable)**

> Hi,
>
> Thanks for the details. Since you could hear the other person but they could not hear you, I'd like to check the microphone input first.
>
> Please confirm which microphone is selected in your browser or call settings and whether the browser has permission to use it. If you're using a headset, let me know its make and whether it is connected by USB, Bluetooth, or an audio jack.
>
> Once we have those details, we can narrow down the next troubleshooting step.

The draft intentionally does **not** claim that changing permissions will solve the issue.

## 5. Escalation packet

If the problem persists after documented checks, summarize:

- Symptom and impact
- Environment and reproducibility
- Verified tests and their outcomes
- Relevant supporting evidence (with personal information removed)
- Outstanding unknowns and specific question for the receiving team

No escalation recommendation should falsely imply that an internal investigation has already happened.
