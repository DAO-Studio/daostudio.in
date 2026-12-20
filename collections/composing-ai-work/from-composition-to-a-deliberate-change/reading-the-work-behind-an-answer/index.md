Title: Reading the work behind an answer

[Read HTML](https://daostudio.in/collections/composing-ai-work/from-composition-to-a-deliberate-change/reading-the-work-behind-an-answer/)

Author: Harsh Joshi

<a id="reading-the-work-behind-an-answer"></a>

# Reading the work behind an answer

A purchasing assistant says the supplier allows payment after thirty days. The reviewer opens the agreement and cannot find the term. The answer is fluent and the disagreement is clear, but where should the investigation begin? Perhaps the assistant read another agreement. Perhaps it added a term to the right one. Perhaps the term was correct when retrieved and changed before it reached the reviewer. The final sentence gives each possibility the same appearance.

[YojnAI](https://daostudio.in/yojnai/)’s tracing and feedback tools were meant to help with this problem: the same wrong answer can require different repairs. We need to follow the agreement into the application, see which term was extracted and find out what reached the reviewer. Then the complaint can tell the team where to look.

<a id="two-runs-that-end-in-the-same-wrong-answer"></a>

## Two runs that end in the same wrong answer

Take two hypothetical runs. In the first, retrieval selects another agreement with a similar name and extraction accurately returns its term. Asking extraction to become more careful would address the wrong part of the work; the source selection needs attention. In another run, the right agreement reaches the model and the term appears only in generation. Now the investigation has a particular step to examine, including the input, instruction and returned value.

Put the two paths beside the same final sentence:

| Recorded part of the work | Wrong source, faithful extraction | Right source, unsupported extraction |
| --- | --- | --- |
| Expected agreement | Supplier A, agreement v2 | Supplier A, agreement v2 |
| Retrieved agreement | Supplier B, agreement v1 | Supplier A, agreement v2 |
| Source term | Thirty days | Fourteen days |
| Extracted term | Thirty days | Thirty days |
| Final answer | Thirty days | Thirty days |
| First investigation | Why did retrieval select B? | Why did extraction return a term absent from A v2? |

In the first run, look at how the application chose the source. In the second, inspect what the extractor received and what it did with it. Now imagine opening a third run and finding just the final sentence. Where would you start?

<a id="what-a-call-log-and-a-step-trace-each-show"></a>

## What a call log and a step trace each show

YojnAI included API-call logging and records for steps within a run. An endpoint, time and response status describe the call; inputs, outputs and relationships between steps describe more of the composition. A processed request can still return a wrong answer, and a step tree shows only the events chosen for recording. A trace is built to answer particular questions, so it is only as useful as what it keeps for them.

**Caution**

**Logs can expose more than the answer.** Leave out the source and a reviewer may never find out that the application read the wrong agreement. Keep every input and the log may contain sensitive terms the answer never disclosed. Decide what the reviewer needs to see, who else can read it and why you’re keeping it.

Our own logging in YojnAI showed why these levels have to stay separate. A central logger recorded one row per API call, while a partner application’s trace service stored callbacks with run and parent-run identifiers, inputs, outputs and feedback. Those rows could keep contributions without guaranteeing a valid execution tree or a history of successive assessments. They show what was recorded; whether the whole explanation and improvement loop worked is a different question.

The finance-research designs exposed a different class of failure: a calculation could mix a price date with another period’s share count, confuse equity with enterprise value, or lose a qualifier such as stock-based compensation while copying a definition. A richer trace helps only if it retains the relevant definition and source. More events cannot repair a calculation whose terms already mean the wrong thing.

<a id="one-explanation-for-the-engineer-another-for-the-operator"></a>

## One explanation for the engineer, another for the operator

An engineer may need to inspect the step that transformed a value. A business operator may need to know why that value is appropriate for the customer's situation. Giving both the same raw log leaves the operator to reconstruct the business meaning, while giving both a fluent explanation can leave the engineer without the execution evidence. The presentation follows the question each person is trying to answer.

Ask the model for an explanation and you get another piece of text to examine. Put it beside the source passage and the tool’s response. Now the reviewer can check which statement the passage supports, which rule permits the action and which assumption is still open. The model’s account of its own internal workings is harder to verify.

<a id="one-run-can-raise-several-questions"></a>

## One run can raise several questions

We designed YojnAI so the same trace could go to several feedback projects. Was the answer accurate? Could the reader use it? Were they entitled to see it? An answer can get full marks on the first question and fail both the others.

The person best placed to check a calculation may have no authority to change the customer’s application. Keeping each reviewer’s question with their answer makes it possible to act on a disagreement. What would you do with an average of their scores?

<a id="what-the-investigation-leads-to"></a>

## What the investigation leads to

If we can’t tell whether the application picked the wrong source, misread the instruction or ran into an exception the customer has yet to resolve, we’ve learnt something about the trace. What would we need to keep from the next run to tell those three possibilities apart?

Tracing, explanation and evaluation each do a different part of the improvement. The trace finds the operation, explanation says what its evidence means, and evaluation asks whether the result was acceptable. Together they can turn a complaint into a source correction, a changed component or a clearer business decision. The investigation gives [the next version](https://daostudio.in/collections/composing-ai-work/from-composition-to-a-deliberate-change/from-feedback-to-a-version-worth-using/) something specific to address, so the change can be examined for the work it actually improves.


Reading path: [Composing AI work](https://daostudio.in/collections/composing-ai-work/) > [From composition to a deliberate change](https://daostudio.in/collections/composing-ai-work/from-composition-to-a-deliberate-change/) > [Reading the work behind an answer](https://daostudio.in/collections/composing-ai-work/from-composition-to-a-deliberate-change/reading-the-work-behind-an-answer/)

Previous in journey: [An agent, a playbook and an application](https://daostudio.in/collections/composing-ai-work/from-composition-to-a-deliberate-change/agent-playbook-and-application/)

Next in journey: [From feedback to a version worth using](https://daostudio.in/collections/composing-ai-work/from-composition-to-a-deliberate-change/from-feedback-to-a-version-worth-using/)
