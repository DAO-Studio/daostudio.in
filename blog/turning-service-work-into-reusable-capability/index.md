Title: Turning service work into reusable capability

[Read HTML](https://daostudio.in/blog/turning-service-work-into-reusable-capability/)

Author: Harsh Joshi

<a id="turning-service-work-into-reusable-capability"></a>

# Turning service work into reusable capability

Suppose the second customer asks for a report that sounds almost exactly like the one a team finished last month. The task looks familiar until the documents arrive: the columns differ, the approval comes from another person and a familiar category means something else. How much of last month's work has the team actually saved?

That question sat inside our service-to-product ambition at DAO Studio. Consulting put us close enough to an organisation to understand a useful problem. A product would let that work accumulate: a configurable application, a reusable mechanism and a handover through which the next team could use and improve it. The next customer would receive more than another round of custom development. The interesting part was finding what could remain stable as the organisation around it changed.

<a id="two-reports-that-only-look-alike"></a>

## Two reports that only look alike

Imagine a team building a weekly purchasing report for a small business. It brings together invoice data, checks missing fields and prepares a manager's summary. Another business asks for something similar. The extraction routine may travel, while supplier records, approval rules and explanations of unusual transactions remain with the first business. The new customer uses another source format, defines a purchasing category differently and has a different approver. The product question is now precise: which mechanism can remain stable across those changes?

The two reports give us a way to examine the resemblance. Perhaps both need to identify a supplier and retain where an amount came from, while only the first uses a particular approval threshold. The common work can become a unit worth maintaining. The threshold remains an explanation of one customer's operation. Copying the whole solution would carry both together; rebuilding everything would throw away the discovery. A product begins to take shape when the team can make that difference usable by somebody else.

<a id="finding-the-stable-part"></a>

## Finding the stable part

The two businesses can agree on an input format, how to mark a missing value and where to find the source of each figure. Each still decides who approves a purchase. When a new document format arrives, the team adapting it needs to account for every field the report uses.

The boundary could be made explicit:

| Shared mechanism | Customer-specific setting |
| --- | --- |
| Return an amount with currency and source location | Which purchasing category it belongs to |
| Represent an absent value as unresolved | Who must supply or review that value |
| Detect an unsupported input format | Which source systems this customer connects |
| Produce a versioned extraction result | Which manager may accept the report |

The second customer can change the right-hand column independently. Imagine getting a blank report. Were there no purchases, or could the software read none of the documents? Give the next team the version, its dependencies and [the conditions under which it was tested](https://daostudio.in/collections/protocols-and-reuse/some-things-never-change/) so they know where to start looking.

<a id="the-studio-s-earlier-proposition"></a>

## The studio’s earlier proposition

The 2022 Startup-as-a-Service proposal joined venture setup to shared delivery. DAO Studio would lead a group supplying strategy, design, engineering, quality assurance and operations. A discounted development fee paid ahead of each phase was paired with a proposed share of future revenue. The product was to reach its first market entry and a handover, then remain listed as a utility under defined platform terms, including an initial exclusive period and a cap on revenue sharing.

That made two different bets. Hands-on work would help a venture reach something useful; a platform listing would give the resulting utility a route beyond the original engagement. The question underneath them still stands: can the reusable part earn its upkeep after the people who created it hand the work over?

A creative and design partnership and a consumer-app prototyping proposal explored different sides of that arrangement. Neither made every partner’s product a studio-owned asset. The intended right to turn the work into a template needed to stay distinct from ownership of the customer’s product and from the actual rights agreed for a particular engagement.

<a id="generalisation-does-not-supply-permission"></a>

## Generalisation does not supply permission

**Caution**

**Whose work is in the template?** Take the customer’s name off it and you may still be looking at their confidential process, a distinctive configuration or material they licensed. Check which parts of the platform, deliverable and data the agreement lets you reuse.

At DAO Studio, our partners owned the products they built on [YojnAI](https://daostudio.in/yojnai/). We could use the platform again. For a particular mapping we might need a licence, permission to generalise it or a fresh implementation. Sometimes all we could take away was a better idea of how to tackle the next job.

<a id="a-handover-is-part-of-the-product-decision"></a>

## A handover is part of the product decision

Consulting can rely on a person who remembers the exceptions. A product has to make more of that knowledge available to the next team. For the report, a handover would explain how to connect the sources, change the permitted configuration, review an uncertain result and recover a failed run. It would also identify the responsibilities that stay with the provider and those the customer's team accepts. These choices give [the shared units a particular operating context](https://daostudio.in/collections/composing-ai-work/from-composition-to-a-deliberate-change/agent-playbook-and-application/).

An easy setup screen can conceal configuration upkeep, evaluation and repair that somebody still has to perform. Without a handover the next team can follow, a supposedly self-service product may simply move that work into a support queue nobody sees. Its value depends on another team being able to run the capability knowing its limits, including the ordinary exceptions that make the report useful to them.

<a id="the-first-adoption-and-the-wider-network"></a>

## The first adoption and the wider network

We also explored [DAOnet](https://daostudio.in/daonet/), a network through which people could discover and compose capabilities. That introduced a circular adoption problem: contributors want demand, while users want capabilities they can already rely on. A service for one customer can reveal the first need, and a working reusable unit can make the next adoption easier. The reporting tool can deliver value to one business before hundreds of others join.

A network could help the next business find that contribution. Why would the business join if getting an ordinary report meant giving away its private process or having to participate in a token system?

<a id="support-can-consume-the-product-budget"></a>

## Support can consume the product budget

Our early plan depended on raising capital. We also wanted service income to fund product development and research. How much would be left after we’d delivered the work and supported the customer?

A low installation cost says little if every new configuration creates hours of unpriced work. Subscription and conversion forecasts help plan the operation once the running service shows what demand and costs really are. The reusable mechanism should reduce reconstruction across customers; otherwise the product budget may only be subsidising repeated custom delivery.

Say the service brings in 100 a month. Delivery takes 60, support takes 15 and common operating costs take 10. That leaves 15 to put aside or spend on the product. One month of unusual requests takes support to 30. There goes the product budget.

Reuse has an economic effect when it changes that arrangement. A clearer setup path might reduce the next customer's delivery effort; a fix to a common mechanism might reduce support across existing customers. Both can release capacity for another improvement. But generalising a capability also creates its own testing, documentation and compatibility work. The relevant comparison includes that upkeep. The product is becoming more sustainable when the shared work costs less than the reconstruction it prevents, without leaving the customer's exceptions unpaid and unattended.

This is why a second adoption matters more than a reusable-looking codebase. It exposes what travels, what has to be configured and what still depends on the original team. Service income can finance discovery; the resulting product has to earn its continuing maintenance through adoption. Research retains a different freedom: it can pursue an important possibility before there is a customer ready to pay for it, provided the studio can afford that time.
