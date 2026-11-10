---

copyright:
  years: 2020, 2026
lastupdated: "2026-11-10"

keywords: getting support for code engine, help for code engine, support for code engine, errors in code engine, slack for code engine, getting support

subcollection: codeengine

---

{{site.data.keyword.attribute-definition-list}}

# Getting help and support for {{site.data.keyword.codeengineshort}}
{: #get-support}

If you have problems or questions about {{site.data.keyword.codeengineshort}}, you can get help by joining the {{site.data.keyword.codeengineshort}} community in Slack, asking questions through a forum, or opening an {{site.data.keyword.cloud_notm}} support case.
{: shortdesc}

* Troubleshoot with [{{site.data.keyword.paver_full}}](http://paver.cloud.ibm.com){: external}. {{site.data.keyword.paver}} is an embedded AI operator that understands your account context, creates a resolution plan, and executes changes on your behalf, while always requiring your approval before touching your live environment.
* Review the [FAQs](/docs/codeengine?topic=codeengine-faqs) in the product documentation.
* Review the [troubleshooting documentation](/docs/codeengine?topic=codeengine-troubleshooting_over) to troubleshoot and resolve common issues.
* Review forums such as Stack Overflow to see whether other users ran into the same issue. If you have technical questions, [post your question on Stack Overflow](https://stackoverflow.com/questions/tagged/ibm-cloud-code-engine){: external} and tag your question with `ibm-cloud-code-engine`.
* Get help from the open source community by searching for information on the internet or by asking questions in forums and on websites that support these tools.
* You can also contact IBM Support by opening a case. To learn about opening an IBM support case, or about support levels and case severities, see [Contacting support](/docs/get-support).

## Providing support case details
{: #support-case-details}

To ensure that the support team can start investigating your case to provide a timely resolution, you must include detailed information along with steps to re-create the issue, if applicable. Review the following types of information to include in your support case for issues with {{site.data.keyword.codeengineshort}}.

* Name of the targeted region. See [Regions for {{site.data.keyword.codeengineshort}}](/docs/codeengine?topic=codeengine-regions).
* Name of your {{site.data.keyword.codeengineshort}} project. See [Working with a project](/docs/codeengine?topic=codeengine-manage-project#target-a-project).
    * For your project, also include its CRN (Cloud Resource Name) and GUID (globally unique identifier). The project details page in the console provides provides a convenient way to obtain project details when troubleshooting. See [How can I see details about a project](/docs/codeengine?topic=codeengine-manage-project#project-details)?

* Name of your app, job, or function.  See [Working with apps in {{site.data.keyword.codeengineshort}}](/docs/codeengine?topic=codeengine-application-workloads), [Working with jobs](/docs/codeengine?topic=codeengine-job-plan), and [Working with Functions](/docs/codeengine?topic=codeengine-fun-work).

* Does your app, job, or function use a a build of your source that is stored in a Git repository or is it stored locally on your workstation?  See [Working with builds](/docs/codeengine?topic=codeengine-plan-build).
    * Name of your build run.
    * Name of your build.
    * Name of the repository for your built image.

* Does your app, job, or function subscribe to an event producer? See [Getting started with subscriptions](/docs/codeengine?topic=codeengine-subscribing-events).
