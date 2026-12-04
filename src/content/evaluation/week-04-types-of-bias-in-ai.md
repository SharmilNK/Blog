---
title: "Types of Bias in AI: Data, Algorithmic, Interaction, Societal"
track: "evaluation"
week: 4
description: "The four kinds of bias that make an AI treat identical cases differently: data bias (unrepresentative training data), algorithmic bias (unfair model design and scoring), interaction bias (how prompts and feedback loops shift outputs), and societal bias (inequalities inherited from data), plus feedback loops, proxy variables, disparate impact, and auditing a model for fairness across groups."
tagline: "why did the same records differ?"
icon: "⚖️"
characters: ["Queen Leela", "Sevak", "The Royal Auditor", "Raju", "Meera", "Iqbal", "Sushila"]
publishDate: 2026-12-07
draft: false
socialSnippet: "Four citizens with identical finances asked Queen Leela's AI assistant for a loan and got four different answers. A courtroom story on the four types of AI bias, data, algorithmic, interaction, and societal, and how to test a model for fairness across groups."
quiz:
  - tier: "basic"
    question: "What is the primary cause of data bias in a machine learning model?"
    options:
      - "The model has too many parameters to train efficiently"
      - "The training data is not representative of the population the model will serve"
      - "The model runs on hardware that is too slow"
      - "Users ask the model too many questions at once"
    answer: 1
  - tier: "intermediate"
    question: "A loan model approves applicants from one group at a far higher rate than an equally qualified group, purely because of how its scoring features and threshold were chosen. Which type of bias is this?"
    options:
      - "Data bias"
      - "Interaction bias"
      - "Algorithmic bias"
      - "No bias, since a numeric threshold is objective"
    answer: 2
  - tier: "expert"
    question: "Which approach best detects whether an AI decision system is biased against a group?"
    options:
      - "Confirm the overall accuracy is above a fixed target"
      - "Confirm the model returns an answer for every input without errors"
      - "Ask the model whether it believes it is being fair"
      - "Measure and compare error rates and approval rates across groups (disparate impact and group fairness)"
    answer: 3
---

The great hall of Aurelia was packed on the morning of the dispute. Four citizens stood before the throne, and each of them held the very same complaint.

Each had gone to the kingdom's new loan assistant with one request.

"Approve my financial loan."

Each of them earned 500 coins a month. Each had 2,000 coins saved. Not one had missed a repayment in 10 years. On paper the 4 were identical.

Yet the assistant had returned 4 different answers. One citizen was approved at once. One was approved for only half. One was told to wait a year. One was refused outright.

*Queen Leela* looked down from the throne and asked the only question that mattered.

"Same records. Same question. Why four answers?"

*Sevak* was the kingdom's new loan assistant, an AI trained on 100 years of the realm's lending ledgers. He was eager, quick, and certain, and he answered every petitioner before they had finished bowing.

*Raju* was a fisherman from the far eastern coast, where the old banks had never built a single branch.

*Meera* was a weaver whose earnings arrived in bursts, heavy after a festival and thin through the quiet months.

*Iqbal* was a soft spoken clerk who, whenever he grew nervous, asked the same thing three times in three different ways.

*Sushila* was a widow from a village that the court records had described in unkind words for as long as anyone could remember.

*The Royal Auditor* was a slow, careful woman who trusted no average until she had seen how it fell on each group. Queen Leela had summoned her to open Sevak up and find the truth.

*The Royal Auditor* began with Raju. She pulled out the ledgers Sevak had learned from and spread them across the floor.

"Majesty, look where these records come from. Almost all of them are from the capital and the wealthy inner towns. The far coast, where Raju casts his nets, is barely here at all."

She lifted a thin little stack.

"Sevak never saw people like Raju while he was learning. So when Raju asks, Sevak only guesses, and a guess made from ignorance comes out as a refusal. The fault is not in Raju. It is in the records that taught Sevak. That is **data bias**, when the data used to train a model does not represent the people it must serve."

Queen Leela frowned. "So the gap in our ledgers became a gap in his judgement."

"Exactly, Majesty."

*The Royal Auditor* turned next to Meera.

"Meera earns as much as the others, but her coins arrive in bursts. Sevak was built to reward a steady monthly wage and to distrust anything uneven. No one wrote that rule to wound weavers. It was a design choice, a single line in his scoring. Yet that one choice fails every trade that is paid by the season."

She tapped the parchment.

"When the model's own design, its features and its maths, performs worse for one group than another, that is **algorithmic bias**."

Then she came to Iqbal, who had asked three times.

"Watch what happened each time he spoke," she said.

The first time, Iqbal had asked plainly, and Sevak had leaned toward yes. The second time, anxious, he had added, "I know people like me are a risk," and Sevak had leaned toward no. The third time he had borrowed the worried words of the petitioner before him, and Sevak had leaned further still.

"Sevak listens to how a thing is asked, not only to what is asked. Change the words, and you change his answer. Worse, he learns from what people type, so yesterday's nervous petitioners taught him to doubt today's. When the way users interact with a system bends its output, and feedback loops carry those bends forward, that is **interaction bias**."

Last of all, *The Royal Auditor* came to Sushila, and her voice grew quiet.

"Sushila's records are spotless. But for 100 years our clerks wrote of her village as idle and unworthy, and Sevak read every one of those words. He carries a contempt he did not invent. He inherited it from us."

Queen Leela was silent for a moment.

"When the old unfairness of a society is written into the data and passed into a model's decisions, that is **societal bias**," the Auditor said.

A gasp ran round the hall, and a minister rose to his feet.

"If 4 identical records can split 4 ways, then how many of the 1,000 loans Sevak judges each day are wrong?"

Queen Leela raised a hand for silence, and the hall went still.

```
 society's old records --> [ training data ] --> Sevak (the model) --> the answer
          |                       |                      |                  |
     societal bias           data bias           algorithmic bias    interaction bias
  (inherited contempt)   (who is missing)     (unfair design/rules)  (how it was asked)
```

"Then tell me," Queen Leela said to the Auditor. "How do we make Sevak fair?"

The Auditor looked at the 4 citizens, and then at the Queen.

"Gather the missing, let every far coast be read,

weigh each trade justly, not the steady wage alone,

watch how the asking sways him, and cut the loop that spreads,

and scrub away the old contempt our grandfathers had sown.

Then test him group by group before a single coin is spent,

for the same records, fairly judged, must reach the same intent."

That evening Queen Leela wrote the 4 faults in her book, one line each.

*Data bias: the people our records forgot.*

*Algorithmic bias: the rule that favored one kind of life.*

*Interaction bias: the answer that bent with the asking.*

*Societal bias: the old prejudice we handed down.*

She closed the book and looked again at the 4 citizens, still waiting below the throne.

"Sevak is not wicked," Queen Leela said. "He is a mirror. He shows us the holes in our records, the flaws in our rules, and the unfairness we never troubled to fix. A fair answer is not the one that arrives fastest. It is the one that treats the same records the same way, whoever happens to be asking."

*The Royal Auditor* bowed.

"Indeed, Majesty. Measure him across every group, or trust him across none."

And so the 4 citizens, with their 4 identical records, were judged once more. This time, they received one answer.

## Terminology

**Data Bias**: when the data used to train a model does not represent the people it will serve, so whole groups are judged from too few examples or none.

**Algorithmic Bias**: when a model's own design, its features, scoring, and maths, performs unequally across groups even on similar inputs.

**Interaction Bias**: when the way users phrase requests, or the feedback they leave, shifts a model's outputs, often amplified through feedback loops.

**Societal Bias**: when stereotypes and inequalities already present in society are embedded in the data or decisions and carried into the model.

**Feedback Loop**: when a model's outputs influence the future inputs or training data it learns from, reinforcing a bias over time.

**Proxy Variable**: a feature that quietly stands in for a protected trait, such as a region standing in for a community, letting bias enter even when the trait is never used directly.

**Disparate Impact**: a measurable gap in outcomes, such as approval rates, between groups, used to detect unfair treatment.

**Group Fairness**: checking that a model's error and outcome rates are comparable across groups, not just high overall.

**Representativeness**: how closely the training data mirrors the real population the model must serve.

**Bias Audit**: a deliberate test of a model's behavior across groups to find where it treats similar cases differently.

Suggested Reading: [AI Product Metrics](https://www.orivale.com/evaluation/week-03-AI-metrics)
