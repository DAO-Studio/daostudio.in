Title: Follow the data

[Read HTML](https://daostudio.in/blog/follow-the-data/)

Author: Harsh Joshi

<a id="follow-the-data"></a>

# Follow the data

You’ve installed the application on your machine. The agreement you’re reading is on the same machine. So is the language model. You ask when an invoice is due, get the wrong answer and click “Send feedback”.

Where did you just send it?

<a id="a-local-model-is-one-part-of-the-system"></a>

## A local model is one part of the system

At DAO Studio we took [YojnAI](https://daostudio.in/yojnai/) into three pilots, in investment banking, operations and the CFO’s office. For the investment banking pilot I fine-tuned Mistral 7B on answers a finance expert had checked against financial tables. The model did about as well as GPT-3.5 on MMLU and scored over 70% on BigBench. I hosted the four-bit model myself for about $1.75 an hour.

What would it cost to run the application? We still had to connect the application to the customer’s records, figure out where an answer had gone wrong and help the people using it put it right.

In our February 2024 design, the customer ran the application, its integrations, the model instances and the database of documents, users and traces. We ran the gateway and shared services at YOJN. We also kept the configuration and metrics databases and a feedback cache.

Which brings me back to that button. The agreement can stay on your machine for its entire life. How much of it have you quoted in your correction?

<a id="where-each-thing-goes"></a>

## Where each thing goes

Suppose you write, “Please count fourteen days from delivery. You’ve counted thirty from the invoice date.” You’ve just put a term of the agreement into a second system. Did the application send the original passage along with your comment? Did it include the invoice?

The [record of the run](https://daostudio.in/collections/composing-ai-work/from-composition-to-a-deliberate-change/reading-the-work-behind-an-answer/) may contain the passage itself, a reference to the document or just the answer. Each gives the person investigating the mistake something different to work with. Each also leaves a different amount of the customer’s information in their hands.

Here’s how I’d follow that request through an application that uses a hosted model.

| Object | Example path | What the customer needs to know |
| --- | --- | --- |
| Source document | Customer store → customer-side retrieval | Which component can read the original? |
| Prepared context | Retrieval → hosted gateway → selected model provider | Which passages leave the local environment? |
| Model result | Provider → application | Where is it retained and attached to the request? |
| Diagnostic trace | Selected steps → diagnostic store | Does it contain passages, identifiers or only operational metadata? |
| Reviewer correction | Review screen → feedback project | Which application and permitted improvement purpose does it serve? |

Move the model onto your own machine and follow the same request again. Does it still go through the gateway? Where does the diagnostic record go? Try the feedback button.

<a id="creation-deployment-improvement-and-compliance-are-separate-jobs"></a>

## Creation, deployment, improvement and compliance are separate jobs

We called these four parts of YojnAI Create, Deploy, Improve and Comply. Create was where we chose [how the application would work](https://daostudio.in/collections/composing-ai-work/from-composition-to-a-deliberate-change/agent-playbook-and-application/). Deploy put a version of it into use. Improve gave us somewhere to examine corrections and try a change. Comply dealt with who could see the information and under what conditions it could pass between people and services.

We began by doing the consulting and installation ourselves. We wanted customers to be able to do more of it on their own. Consider what that asks of [the people running the business](https://daostudio.in/blog/the-organisation-around-the-ai/). When the supplier changes the payment terms, can they tell the application which invoices the new agreement covers? Who checks the first answer it gives under the new terms?

<a id="who-runs-it-and-who-owns-it"></a>

## Who runs it, and who owns it

Our partners owned the applications they built on YojnAI. We could use the platform again with another partner. Suppose we wrote a check for one partner’s agreements. Could we use it with the next?

The person who administers the machine can copy the code in a few seconds. To decide what can go into the next installation, we need to know whose code it is, whether the check contains any of the first partner’s terms and what the licence for the model allows.

<a id="diagnostics-is-a-use-not-merely-a-by-product"></a>

## Who gets to use the correction?

A support engineer might need the offending passage to reproduce the error. A developer might want to keep the same example to test the next release. And it’s quite a good example. Could we use it to improve the model for everybody?

In YojnAI’s terms, diagnostic and improvement uses depended on consent. You should be able to follow that decision through the system. If you agree to let us investigate the error, who gets the passage? When do we delete it? If you decline to share it for training, what keeps it out of the training data?

<a id="the-exit-is-part-of-the-choice"></a>

## The exit is part of the choice

Now suppose you decide to stop using our service. You have the application, the model and the agreement. Switch off our gateway. Can you still ask when the invoice is due?

To try that, you’ll need the configuration for the version you’re running, the records it depends on, a way to replace any services you still call and the right to run the model and tools in their new home. Try restoring an earlier version with your own data as well. Find out what you can export and what happens to the copies we hold.

You may well prefer to pay somebody else to keep a gateway running. I’d like to know what I’m paying them to do. I’d also like to know where my correction went.
