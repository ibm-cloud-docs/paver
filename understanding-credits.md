---

copyright:
  years: 2026
lastupdated: "2026-11-04"

keywords: paver credits, paver pricing, paver plans, paver usage, paver billing, paver tokens

subcollection: paver

---

{{site.data.keyword.attribute-definition-list}}

# Understanding credits for {{site.data.keyword.paver}} in {{site.data.keyword.cloud_notm}}
{: #paver-understanding-credits}

Learn about how {{site.data.keyword.paver_full}} measures and bills usage in credits so that you can understand what your requests use.
{: shortdesc}

Credits give you one consistent way to understand what {{site.data.keyword.paver}} costs. Each request you give {{site.data.keyword.paver}}, such as investigating an issue, deploying an application, or reviewing your security settings, uses credits. The number of credits depends on the resources the request needs to complete the action.

## Monthly allocation
{: #paver-credits-monthly-allocation}

Your plan sets how many credits you get each month. For more information about plans, see [{{site.data.keyword.paver}} plans in {{site.data.keyword.cloud_notm}}](/docs/paver?topic=paver-paver-plans). To update your plan, see [Switching plans for {{site.data.keyword.paver}} in {{site.data.keyword.cloud_notm}}](/docs/paver?topic=paver-switch-plan).

- On the Free plan, your monthly allocation is the limit, and when you hit that limit, {{site.data.keyword.paver}} works in a read-only mode where you can still ask questions, but {{site.data.keyword.paver}} can't take actions on your behalf.
- On the Professional plan, there is a set cost for a higher monthly allocation of credits. When you hit the limit, {{site.data.keyword.paver}} keeps working, and you pay for additional credits as you use them with the Pay-As-You-Go model per credit. Additional credits are billed automatically to your {{site.data.keyword.cloud_notm}} account. For pricing details, refer to the pricing plan details on the **Billing** page in your {{site.data.keyword.paver}} settings where you can review and update your plan.

## Credits and tokens
{: #paver-credits-tokens}

Language models work in tokens, which are the pieces of text that a model reads and writes. Every request uses two kinds:

- Input tokens, which are your request and the information {{site.data.keyword.paver}} reads from your environment to act on it, such as command output and resource details.
- Output tokens, which are what the model writes, including its plans, the commands it proposes, and its answers to you.

{{site.data.keyword.paver}} also does work that tokens don't measure, and credits cover that too. For example:

Workspace time
:   How long the isolated workspace for {{site.data.keyword.paver}} runs while it carries out your request, for example while it runs commands against your resources.

Web searches
:   The number of web searches is counted each time {{site.data.keyword.paver}} searches the web while it works.

Data written
:   The files and other data that {{site.data.keyword.paver}} stores for you, such as reports it creates.

{{site.data.keyword.paver}} keeps track of these and converts all of them to credits.

### Typical credit usage in {{site.data.keyword.paver}}
{: #paver-credits-typical-usage}

Credit use depends on how much {{site.data.keyword.paver}} reads, how long it works, and which tools handle the request. The following table gives examples to show a sense of scale.

| Request type | Example | Typical credit use |
| ------------ | ------- | ------------------ |
| Quick questions | A few short questions, such as which service suits a workload, what it costs, or what command deploys an app | Less than 1 credit |
| Account lookups | Listing the apps in your account and reviewing which ones can scale to zero | About 5 credits |
| Security assessment | Reviewing IAM settings, checking for exposed resources, secrets, and logging gaps, and writing up reports | About 75 credits |
| Extended working session | A 45-minute session that covers an application's architecture, deployment, troubleshooting, cost, and hardening | About 250 credits |
{: caption="Examples of typical credit use" caption-side="bottom"}

If you're approaching your monthly allocation on the Free plan, you can [switch to the Professional plan](/docs/paver?topic=paver-switch-plan) at any time.

## What happens when the Free plan credits run out?
{: #paver-credits-free-exhausted}

When your Free plan credits are used up, {{site.data.keyword.paver}} switches to support mode until your next monthly allocation.

In support mode, {{site.data.keyword.paver}} can carry out only read-only actions, with limited scope, and can help you open a support case. It can't make changes to your resources.
{: note}

To keep working without these limits, update to the Professional plan. For steps, see [Switching plans for {{site.data.keyword.paver}} in {{site.data.keyword.cloud_notm}}](/docs/paver?topic=paver-switch-plan).
