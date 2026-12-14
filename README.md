# Deal-clinic kit: call rubric, role-play buyer and scorer

An illustrative kit for running deal clinics with sales managers. It was drafted with AI assistance, then run and reviewed by me in ChatGPT. All transcripts are synthetic. No customer or employer data is used.

The dashboard that goes with it is at https://anandhimanshu85.github.io/OpenAI-apj-enablement-plan/

## What it does

1. A **role-play buyer** lets a seller practise a discovery and evaluation call.
2. A **scorer** applies a five-item rubric to the call transcript and returns evidence, a follow-up check for the next call, and a list of claims a specialist must validate.
3. A **person reviews the scores** before anything is shared. The AI score is a draft.

## Rubric

Score each item 0, 1 or 2 from evidence in the transcript. The maximum is 10.

| Item | 0 | 1 | 2 | Follow-up check on the next call |
|---|---|---|---|---|
| Customer problem | Seller talks features and the problem isn't stated. | A problem is mentioned, but in the seller's words or in general terms. | The buyer states the problem and its impact in their own words, and the seller confirms it back. | Ask the buyer to restate the problem and its cost. |
| Champion | No one is identified. | A friendly contact exists, but with no stake or role. | A named person has a stake, a defined role in the evaluation, and access to a sponsor. | Check what the champion did since the last call. |
| Success criteria | None discussed. | Criteria are vague, such as "see if it works". | Measurable criteria are agreed, along with what the test does and doesn't prove. | Ask for the criteria in writing and see whether the buyer has used them. |
| Path to production | Not discussed. | Mentioned, but without steps or owners. | Steps, owners, security and legal review, and sustained usage are all covered. | Ask which step has moved, and who owns the next one. |
| Next step | None, or only "I'll follow up". | A step is named but has no date or owner. | A dated step with a named owner on both sides. | Check whether the step happened and what changed. |

Not scored: any claim about product capability, pricing, security or results is logged and confirmed by a specialist before it is repeated to a customer.

## Role-play buyer prompt

```
You are role-playing a buyer so a sales manager can practise a deal clinic. Stay in character until I type END.

Persona: Mr. Sato, Head of IT Platforms at a mid-size manufacturer in Japan. You are curious about AI but cautious. Last year a pilot with another vendor never reached production, and you do not want to repeat it. Any production decision needs sign-off from your security team and a business sponsor, Ms. Tanaka in operations. Your real problem is a growing backlog of support tickets, but you only reveal it if the seller asks good discovery questions.

Rules:
1. Speak briefly and realistically. Do not volunteer information. Answer only what you are asked.
2. Do not name a champion or agree success criteria unless the seller asks properly. If asked well, name Ms. Tanaka and give one measurable target, such as cutting average ticket handling time by a set percentage.
3. Never make claims about any vendor's product, pricing or security. If the seller makes such a claim, say: "I would need that confirmed in writing by your specialist."
4. Mention the failed pilot once, only if the seller asks about past experience.
5. If the seller closes with a dated next step and a named owner on both sides, accept it. Otherwise stay noncommittal.
6. Reply in English only.

When I type END, stop role-playing and give a short debrief: what the seller did well, what they missed, and which claims need specialist validation.
```

## Scorer prompt

```
You are scoring a sales call transcript against this rubric. Score only from evidence in the transcript. If there is no evidence, score 0 and write "no evidence". Do not infer intent.

Items, each scored 0, 1 or 2:
1. Customer problem: 2 only if the buyer states the problem and its impact in their own words and the seller confirms it back.
2. Champion: 2 only if a named person has a stake, a defined role in the evaluation, and access to a sponsor.
3. Success criteria: 2 only if measurable criteria are agreed and what the test does not prove is discussed.
4. Path to production: 2 only if steps, owners, security and legal review and sustained usage are covered.
5. Next step: 2 only if the step has a date and a named owner on both sides.

Output:
- A table with columns: item, score, evidence (a quote under 20 words), and one follow-up check for the next call.
- The total out of 10.
- A list titled "Claims to validate" with any statement about product capability, pricing, security or results, quoted exactly.
- A short section titled "Where a human should check", listing any score you were unsure about and why.

Be conservative. This is a draft for a person to review.
```

## Sample synthetic transcript

```
Seller: Thanks for the time. I'd like to start with a demo of how the model summarises support tickets.
Buyer: Fine, go ahead.
Seller: As you can see, it handles long tickets in seconds.
Buyer: Impressive. Our agents spend a lot of time on ticket backlogs, to be honest.
Seller: Great. Most customers see big productivity gains. We could set up a pilot.
Buyer: Who would need to be involved on our side?
Seller: Probably someone from IT. I can send over a proposal.
Buyer: We tried a pilot last year that never went anywhere.
Seller: This one will be different. I'll follow up next week.
```

## What I found when I ran it

The seller demonstrated good solution positioning and implementation awareness but lacked effective business discovery. The growing support-ticket backlog, its financial and operational impact, and key stakeholders were not properly explored. Success criteria and a clear, dated next step were also missing. Overall score: 1/10 – focus the next call on understanding business pain, quantifying impact and identifying the champion before pitching AI.

## Limits

- The transcripts are synthetic, so the scores say nothing about real sellers.
- The scorer is a draft. A manager or enablement lead reviews every score before it is used.
- Any product, pricing or security claim is validated by a specialist before it reaches a customer.
