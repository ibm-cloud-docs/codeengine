---

copyright:
  years: 2026
lastupdated: "2026-12-08"

keywords: functions in code engine, functions, serverless, copy create function in code engine, function workloads in code engine, function, copy, duplicate, clone

subcollection: codeengine

---

{{site.data.keyword.attribute-definition-list}}

# Copying a {{site.data.keyword.codeengineshort}} function to create a new function
{: #fun-copycreate}

With {{site.data.keyword.codeenginefull}}, you can create a new function by copying the configuration of an existing function. The *copy create* feature duplicates the configuration settings of a source function — including the reference to the code bundle, the runtime, inline code, resource allocation, scaling settings, endpoint visibility, and environment variables — into a new function that you can then customize independently.
{: shortdesc}

The new function is created as a separate, independent workload. Changes to the original function after copying do not affect the new function, and vice versa.

Before you begin, make sure that an existing function is already created in your project.

## What is copied when you use copy create?
{: #fun-copycreate-what-is-copied}

When you copy a function to create a new function, the following configuration is copied from the source function to the new function.

| Configuration | Description |
| --- | --- |
| Code bundle reference | The reference to the code bundle, including the registry, namespace, repository, and tag. See [Creating function workloads from existing code bundles](/docs/codeengine?topic=codeengine-fun-create-existing). |
| Registry secret | The registry secret that is used to pull the code bundle, if specified. |
| Runtime | The runtime that is used by the function. See [Runtimes](/docs/codeengine?topic=codeengine-fun-runtime). |
| Inline code | The source code of the function, if the function was created with inline code. See [Creating function workloads with inline code](/docs/codeengine?topic=codeengine-fun-create-inlinecode). |
| Resource allocation | The CPU and memory that are assigned to the function. See [Supported memory and CPU combinations for functions](/docs/codeengine?topic=codeengine-fun-runtime#fun-supported-combo). |
| Scaling settings | The scaling settings of the function, such as the scale-down delay. See [Can I keep my function instance alive longer?](/docs/codeengine?topic=codeengine-fun-work#functions-scale). |
| Endpoint visibility | The visibility setting (public, private, or project) for the function endpoint. See [Options for visibility for a {{site.data.keyword.codeengineshort}} function](/docs/codeengine?topic=codeengine-fun-work#optionsvisibilityfun). |
| Environment variables | All literal environment variables and references to secrets and configmaps. See [Working with environment variables](/docs/codeengine?topic=codeengine-envvar). |
{: caption="Configuration that is copied when you use copy create" caption-side="bottom"}

The new function is assigned the name that you specify.

Build information and custom domain mappings are **not** copied to the new function. If the source function is built from a source repository, the build configuration of the source function is not included in the copy. Mappings of your own domain names to the source function are not included in the copy either. The endpoint visibility setting (public, private, or project) is copied as part of the function configuration.
{: note}

## Copying a function from the console
{: #fun-copycreate-console}

You can create a new function by copying the configuration of an existing function with the {{site.data.keyword.codeengineshort}} console.

1. From the [{{site.data.keyword.codeengineshort}} Projects page](https://cloud.ibm.com/codeengine/projects){: external}, go to your project.
2. Click **Functions** to open a list of your functions.
3. Select one of the following ways to click **Create copy**:
    * Click the name of the function that you want to copy to open its function page. Then click the **dropdown chevron** in the upper right corner of the page and select **Create copy**.
    * In the functions list, click the row actions icon (⋮) of the function that you want to copy and select **Create copy**.
4. On the Create function page, the configuration of the source function is pre-populated. Enter a unique name for the new function. Use a name that is unique within the project.
5. Review and optionally modify any configuration settings for the new function, such as the code bundle reference, runtime, inline code, resource allocation, or environment variables.
6. Click **Create** to create the new function.
7. After the function status changes to **Ready**, you can test the function. Click **Test function** and then click **Send request**. To open the function in a web page, click **Function URL**.

The new function behaves as an independent workload. The source function is not affected by any changes to the new function, and vice versa.

## Updating a copied function
{: #fun-copycreate-update}

After the new function is created, you can update it in the same ways as any other {{site.data.keyword.codeengineshort}} function. For more information, see [Creating function workloads from existing code bundles](/docs/codeengine?topic=codeengine-fun-create-existing), [Creating function workloads with inline code](/docs/codeengine?topic=codeengine-fun-create-inlinecode), and [Creating function workloads with repository source code](/docs/codeengine?topic=codeengine-fun-create-repo).

If you want the new function to be built from a source repository, you must specify the build information for the new function because it is not copied from the source function. If you want to use a custom domain, you must create a [custom domain mapping](/docs/codeengine?topic=codeengine-fun-domainmapping) for the new function.
