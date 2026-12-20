Title: From feedback to a version worth using

[Read HTML](https://daostudio.in/collections/composing-ai-work/from-composition-to-a-deliberate-change/from-feedback-to-a-version-worth-using/)

Author: Harsh Joshi

<a id="from-feedback-to-a-version-worth-using"></a>

# From feedback to a version worth using

The purchasing assistant says thirty days. The reviewer says fourteen. It’s tempting to add the correction to the training examples and try again. What if the assistant has read the previous agreement? The old document is still sitting there, waiting for the next request.

The objection opens a choice about what to improve. A source, a step, an explanation and the task itself can each need attention. [YojnAI](https://daostudio.in/yojnai/)’s improvement idea connected the reviewer’s objection to that choice through feedback projects, improvement jobs that produce a candidate version, and application versions chosen on purpose. The aim was a system that could become more useful through experience, with the team able to recognise which change it was choosing.

<a id="what-a-reviewer-s-objection-carries-with-it"></a>

## What a reviewer's objection carries with it

The agreement's identity and version make the objection specific. The current document may resolve the immediate case, while the retrieval path needs a way to recognise which agreement applies next time. This is a different improvement from teaching the model to interpret an unfamiliar clause. Both can begin with the same negative rating; the context determines where that rating can become useful work.

Suppose the team has the current agreement. Is the answer so complicated that the reader can’t act on it? Or has the assistant revealed a term the reader had no right to see? One calls for a clearer explanation, the other for a change in access. Keep the reviewer’s question and expected answer with the run and configuration they examined.

<a id="different-reviewers-contribute-different-things"></a>

## Different reviewers contribute different things

YojnAI’s intended design kept access roles, which decide who can review, apart from expertise weighting, which decides how much each reviewer’s assessment counts, and let a feedback project’s settings differ from the app’s defaults. The same execution could be evaluated for several purposes: a domain expert might judge an interpretation, an end user its usefulness, and another reviewer whether the operation was appropriate. Keeping their questions visible made room for disagreement that the product actually needed to address. A single combined score could hide that difference before anyone understood it.

Expertise weighting also left a separate decision: who releases the change. The person best placed to identify an error need not be the person responsible for changing the customer's application. Their contribution can be valuable precisely because it informs someone else's choice. “Human in the loop” acquires a practical meaning when the system gives that contribution a question, a context and a route into the work.

<a id="change-the-part-that-caused-the-problem"></a>

## Change the part that caused the problem

An application can improve through a source correction, a revised tool, a new check, a prompt change, a workflow change or model adaptation. That range was part of the appeal of treating YojnAI as [a composition](https://daostudio.in/collections/composing-ai-work/from-composition-to-a-deliberate-change/agent-playbook-and-application/). The team could examine which contribution carried the failure and change it, while retaining the other work that remained useful.

If extraction keeps missing a term across a family of documents, try another model or training method. If the extractor found the term and the next step lost its source, inspect the handoff. [Following the work behind the answer](https://daostudio.in/collections/composing-ai-work/from-composition-to-a-deliberate-change/reading-the-work-behind-an-answer/) can save the team an entire round of training.

<a id="the-candidate-meets-more-than-its-original-failure"></a>

## The candidate meets more than its original failure

Try the revised version on the disputed agreement. Now give it the work the previous version got right. Did the new model take longer? Which valid agreements did the narrower search leave out? How often did the extra check hold up an ordinary purchase?

For the purchasing example, we can specify a small comparison before running it:

| Case | What the comparison must examine |
| --- | --- |
| Old and current agreements are both present | Select the applicable version and retain its identity |
| A valid clause uses unfamiliar wording | Interpret the term and retain the source location |
| The delivery date is missing | Ask for it rather than invent it |
| The reviewer has already corrected a term | Preserve the correction against an older callback |

Now imagine a source-selection change fixes the first case but drops the source location in the second. It has repaired the immediate complaint while making review harder. A larger model might resolve the unfamiliar wording but take longer on ordinary requests. Neither trade-off disappears inside an overall accuracy score. The team needs the case-level results and the operating consequence before choosing between them.

In YojnAI’s design, a reviewer could select an app, its version, a trace and the step in dispute. The feedback went into a project. An administrator could version the project for fine-tuning, run the job and inspect the result before choosing a version to push to the app’s environment. We also designed a way to revert in one click.

In April 2024, differential and cumulative fine-tuning were in beta. A project’s access rules determined who could review a run. Expertise weights helped the team weigh those reviews. Someone still had to choose what to release.

<a id="choosing-which-version-to-release"></a>

## Choosing which version to release

A team might try a better extractor with one group of users first. Keep the version they chose, the reason they chose it and the cases they want reviewed before anyone else gets it.

Recovery belongs to the same choice. If the new version changes a behaviour somebody relies on, the team needs to understand the difference and, where appropriate, return to an earlier arrangement with its dependencies intact. The sequence from objection to investigation, comparison and release makes learning useful to another person. They can understand which part changed, why it was chosen and what work the application should now do better.


Reading path: [Composing AI work](https://daostudio.in/collections/composing-ai-work/) > [From composition to a deliberate change](https://daostudio.in/collections/composing-ai-work/from-composition-to-a-deliberate-change/) > [From feedback to a version worth using](https://daostudio.in/collections/composing-ai-work/from-composition-to-a-deliberate-change/from-feedback-to-a-version-worth-using/)

Previous in journey: [Reading the work behind an answer](https://daostudio.in/collections/composing-ai-work/from-composition-to-a-deliberate-change/reading-the-work-behind-an-answer/)
