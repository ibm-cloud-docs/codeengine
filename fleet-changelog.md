---

copyright:
  years: 2026

lastupdated: "2026-12-07"


keywords: change log, version history, vsi image, serverless fleets

subcollection: codeengine

---

{{site.data.keyword.attribute-definition-list}}

<!-- The content in this topic is auto-generated except for reuse-snippets indicated with {[ ]}. -->

# Worker Image Changelog v1.0
{: #fleets-worker-changelog-v1_0}

View information of version changes for major, minor, and patch updates that are available for your {{site.data.keyword.codeengineshort}} fleet workers that run this version. When a new version of the worker image becomes available, fleet workers will automatically use the latest available version of this image. 
{: shortdesc}

For more information about Nvidia CUDA drivers including lifecycle and compatibility modes, see [NVIDIA Data Center Drivers](https://docs.nvidia.com/datacenter/tesla/drivers/introduction.html) and [NVIDIA Data Center Driver Release Notes](https://docs.nvidia.com/datacenter/tesla/index.html#r580-driver-release-notes).



## Version v1.0
{: #fleets-worker-changelog-contents-v1_0}



### Worker image `v1.0.407`, released 07 December 2026
{: #fleets-worker-boms-v1_0_407}

The following table shows the components included in the {{site.data.keyword.codeengineshort}} fleet worker image v1.0.407.
{: shortdesc}

| Component | Version | Description |
| ---- | ---- | ---- |
| UBUNTU_24_04 | Kernel: 6.8.0-1070 <br/> podman: 4.9.3 <br/> s3fs: 1.93 | Resolves the following CVEs: <br/> [CVE-2023-45929](https://nvd.nist.gov/vuln/detail/cve-2023-45929){: external}, [CVE-2024-52005](https://nvd.nist.gov/vuln/detail/cve-2024-52005){: external}, [CVE-2025-5222](https://nvd.nist.gov/vuln/detail/cve-2025-5222){: external}, [CVE-2026-105437](https://nvd.nist.gov/vuln/detail/cve-2026-105437){: external}, [CVE-2026-107161](https://nvd.nist.gov/vuln/detail/cve-2026-107161){: external}, [CVE-2026-107493](https://nvd.nist.gov/vuln/detail/cve-2026-107493){: external}, [CVE-2026-107496](https://nvd.nist.gov/vuln/detail/cve-2026-107496){: external}, [CVE-2026-111760](https://nvd.nist.gov/vuln/detail/cve-2026-111760){: external}, [CVE-2026-115557](https://nvd.nist.gov/vuln/detail/cve-2026-115557){: external}, [CVE-2026-119371](https://nvd.nist.gov/vuln/detail/cve-2026-119371){: external}, [CVE-2026-119372](https://nvd.nist.gov/vuln/detail/cve-2026-119372){: external}, [CVE-2026-119373](https://nvd.nist.gov/vuln/detail/cve-2026-119373){: external}, [CVE-2026-119374](https://nvd.nist.gov/vuln/detail/cve-2026-119374){: external}, [CVE-2026-119375](https://nvd.nist.gov/vuln/detail/cve-2026-119375){: external}, [CVE-2026-119376](https://nvd.nist.gov/vuln/detail/cve-2026-119376){: external}, [CVE-2026-119377](https://nvd.nist.gov/vuln/detail/cve-2026-119377){: external}, [CVE-2026-119378](https://nvd.nist.gov/vuln/detail/cve-2026-119378){: external}, [CVE-2026-119379](https://nvd.nist.gov/vuln/detail/cve-2026-119379){: external}, [CVE-2026-11940](https://nvd.nist.gov/vuln/detail/cve-2026-11940){: external}, [CVE-2026-119591](https://nvd.nist.gov/vuln/detail/cve-2026-119591){: external}, [CVE-2026-11972](https://nvd.nist.gov/vuln/detail/cve-2026-11972){: external}, [CVE-2026-119741](https://nvd.nist.gov/vuln/detail/cve-2026-119741){: external}, [CVE-2026-121482](https://nvd.nist.gov/vuln/detail/cve-2026-121482){: external}, [CVE-2026-129833](https://nvd.nist.gov/vuln/detail/cve-2026-129833){: external}, [CVE-2026-129837](https://nvd.nist.gov/vuln/detail/cve-2026-129837){: external}, [CVE-2026-129975](https://nvd.nist.gov/vuln/detail/cve-2026-129975){: external}, [CVE-2026-137992](https://nvd.nist.gov/vuln/detail/cve-2026-137992){: external}, [CVE-2026-19445](https://nvd.nist.gov/vuln/detail/cve-2026-19445){: external}, [CVE-2026-19553](https://nvd.nist.gov/vuln/detail/cve-2026-19553){: external}, [CVE-2026-41256](https://nvd.nist.gov/vuln/detail/cve-2026-41256){: external}, [CVE-2026-41257](https://nvd.nist.gov/vuln/detail/cve-2026-41257){: external}, [CVE-2026-43895](https://nvd.nist.gov/vuln/detail/cve-2026-43895){: external}, [CVE-2026-43896](https://nvd.nist.gov/vuln/detail/cve-2026-43896){: external}, [CVE-2026-44777](https://nvd.nist.gov/vuln/detail/cve-2026-44777){: external}, [CVE-2026-49839](https://nvd.nist.gov/vuln/detail/cve-2026-49839){: external}, [CVE-2026-53783](https://nvd.nist.gov/vuln/detail/cve-2026-53783){: external}, [CVE-2026-53784](https://nvd.nist.gov/vuln/detail/cve-2026-53784){: external}, [CVE-2026-53785](https://nvd.nist.gov/vuln/detail/cve-2026-53785){: external}, [CVE-2026-53786](https://nvd.nist.gov/vuln/detail/cve-2026-53786){: external}, [CVE-2026-53788](https://nvd.nist.gov/vuln/detail/cve-2026-53788){: external}, [CVE-2026-53789](https://nvd.nist.gov/vuln/detail/cve-2026-53789){: external}, [CVE-2026-53790](https://nvd.nist.gov/vuln/detail/cve-2026-53790){: external}, [CVE-2026-53791](https://nvd.nist.gov/vuln/detail/cve-2026-53791){: external}, [CVE-2026-53792](https://nvd.nist.gov/vuln/detail/cve-2026-53792){: external}, [CVE-2026-53793](https://nvd.nist.gov/vuln/detail/cve-2026-53793){: external}, [CVE-2026-53794](https://nvd.nist.gov/vuln/detail/cve-2026-53794){: external}, [CVE-2026-53795](https://nvd.nist.gov/vuln/detail/cve-2026-53795){: external}, [CVE-2026-53796](https://nvd.nist.gov/vuln/detail/cve-2026-53796){: external}, [CVE-2026-53797](https://nvd.nist.gov/vuln/detail/cve-2026-53797){: external}, [CVE-2026-53798](https://nvd.nist.gov/vuln/detail/cve-2026-53798){: external}, [CVE-2026-53799](https://nvd.nist.gov/vuln/detail/cve-2026-53799){: external}, [CVE-2026-53800](https://nvd.nist.gov/vuln/detail/cve-2026-53800){: external}, [CVE-2026-53801](https://nvd.nist.gov/vuln/detail/cve-2026-53801){: external}, [CVE-2026-53802](https://nvd.nist.gov/vuln/detail/cve-2026-53802){: external}, [CVE-2026-53803](https://nvd.nist.gov/vuln/detail/cve-2026-53803){: external}, [CVE-2026-63379](https://nvd.nist.gov/vuln/detail/cve-2026-63379){: external}, [CVE-2026-70452](https://nvd.nist.gov/vuln/detail/cve-2026-70452){: external}, [CVE-2026-70453](https://nvd.nist.gov/vuln/detail/cve-2026-70453){: external}, [CVE-2026-70454](https://nvd.nist.gov/vuln/detail/cve-2026-70454){: external}, [CVE-2026-70455](https://nvd.nist.gov/vuln/detail/cve-2026-70455){: external}, [CVE-2026-70456](https://nvd.nist.gov/vuln/detail/cve-2026-70456){: external}, [CVE-2026-70457](https://nvd.nist.gov/vuln/detail/cve-2026-70457){: external}, [CVE-2026-70458](https://nvd.nist.gov/vuln/detail/cve-2026-70458){: external}, [CVE-2026-70459](https://nvd.nist.gov/vuln/detail/cve-2026-70459){: external}, [CVE-2026-70460](https://nvd.nist.gov/vuln/detail/cve-2026-70460){: external}, [CVE-2026-70461](https://nvd.nist.gov/vuln/detail/cve-2026-70461){: external}, [CVE-2026-70462](https://nvd.nist.gov/vuln/detail/cve-2026-70462){: external}, [CVE-2026-70463](https://nvd.nist.gov/vuln/detail/cve-2026-70463){: external}, [CVE-2026-70464](https://nvd.nist.gov/vuln/detail/cve-2026-70464){: external}, [CVE-2026-7210](https://nvd.nist.gov/vuln/detail/cve-2026-7210){: external}, [CVE-2026-76642](https://nvd.nist.gov/vuln/detail/cve-2026-76642){: external}, [CVE-2026-82049](https://nvd.nist.gov/vuln/detail/cve-2026-82049){: external}, [CVE-2026-84786](https://nvd.nist.gov/vuln/detail/cve-2026-84786){: external} |
| Nvidia CUDA | Driver: 580.196.11 <br/> Toolkit: 12.6.3 <br/> NVIDIA Fabric Manager: 580.196.11 | |
{: caption="Worker image v1.0.407" caption-side="bottom"}
{: #fleets-worker-boms-v1_0_407-component-table}


### Worker image `v1.0.400`, released 30 November 2026
{: #fleets-worker-boms-v1_0_400}

The following table shows the components included in the {{site.data.keyword.codeengineshort}} fleet worker image v1.0.400.
{: shortdesc}

| Component | Version | Description |
| ---- | ---- | ---- |
| UBUNTU_24_04 | Kernel: 6.8.0-1070 <br/> podman: 4.9.3 <br/> s3fs: 1.93 | Resolves the following CVEs: <br/> [CVE-2025-11961](https://nvd.nist.gov/vuln/detail/cve-2025-11961){: external}, [CVE-2025-1352](https://nvd.nist.gov/vuln/detail/cve-2025-1352){: external}, [CVE-2025-1376](https://nvd.nist.gov/vuln/detail/cve-2025-1376){: external}, [CVE-2026-102265](https://nvd.nist.gov/vuln/detail/cve-2026-102265){: external}, [CVE-2026-102269](https://nvd.nist.gov/vuln/detail/cve-2026-102269){: external}, [CVE-2026-102633](https://nvd.nist.gov/vuln/detail/cve-2026-102633){: external}, [CVE-2026-103111](https://nvd.nist.gov/vuln/detail/cve-2026-103111){: external}, [CVE-2026-106454](https://nvd.nist.gov/vuln/detail/cve-2026-106454){: external}, [CVE-2026-107364](https://nvd.nist.gov/vuln/detail/cve-2026-107364){: external}, [CVE-2026-107708](https://nvd.nist.gov/vuln/detail/cve-2026-107708){: external}, [CVE-2026-107778](https://nvd.nist.gov/vuln/detail/cve-2026-107778){: external}, [CVE-2026-107884](https://nvd.nist.gov/vuln/detail/cve-2026-107884){: external}, [CVE-2026-109518](https://nvd.nist.gov/vuln/detail/cve-2026-109518){: external}, [CVE-2026-110602](https://nvd.nist.gov/vuln/detail/cve-2026-110602){: external}, [CVE-2026-112314](https://nvd.nist.gov/vuln/detail/cve-2026-112314){: external}, [CVE-2026-112315](https://nvd.nist.gov/vuln/detail/cve-2026-112315){: external}, [CVE-2026-112316](https://nvd.nist.gov/vuln/detail/cve-2026-112316){: external}, [CVE-2026-112317](https://nvd.nist.gov/vuln/detail/cve-2026-112317){: external}, [CVE-2026-112318](https://nvd.nist.gov/vuln/detail/cve-2026-112318){: external}, [CVE-2026-112319](https://nvd.nist.gov/vuln/detail/cve-2026-112319){: external}, [CVE-2026-112320](https://nvd.nist.gov/vuln/detail/cve-2026-112320){: external}, [CVE-2026-112321](https://nvd.nist.gov/vuln/detail/cve-2026-112321){: external}, [CVE-2026-112322](https://nvd.nist.gov/vuln/detail/cve-2026-112322){: external}, [CVE-2026-112323](https://nvd.nist.gov/vuln/detail/cve-2026-112323){: external}, [CVE-2026-113351](https://nvd.nist.gov/vuln/detail/cve-2026-113351){: external}, [CVE-2026-115506](https://nvd.nist.gov/vuln/detail/cve-2026-115506){: external}, [CVE-2026-117610](https://nvd.nist.gov/vuln/detail/cve-2026-117610){: external}, [CVE-2026-118370](https://nvd.nist.gov/vuln/detail/cve-2026-118370){: external}, [CVE-2026-118380](https://nvd.nist.gov/vuln/detail/cve-2026-118380){: external}, [CVE-2026-118669](https://nvd.nist.gov/vuln/detail/cve-2026-118669){: external}, [CVE-2026-119079](https://nvd.nist.gov/vuln/detail/cve-2026-119079){: external}, [CVE-2026-119194](https://nvd.nist.gov/vuln/detail/cve-2026-119194){: external}, [CVE-2026-119196](https://nvd.nist.gov/vuln/detail/cve-2026-119196){: external}, [CVE-2026-119197](https://nvd.nist.gov/vuln/detail/cve-2026-119197){: external}, [CVE-2026-124317](https://nvd.nist.gov/vuln/detail/cve-2026-124317){: external}, [CVE-2026-125704](https://nvd.nist.gov/vuln/detail/cve-2026-125704){: external}, [CVE-2026-128241](https://nvd.nist.gov/vuln/detail/cve-2026-128241){: external}, [CVE-2026-134703](https://nvd.nist.gov/vuln/detail/cve-2026-134703){: external}, [CVE-2026-18238](https://nvd.nist.gov/vuln/detail/cve-2026-18238){: external}, [CVE-2026-18313](https://nvd.nist.gov/vuln/detail/cve-2026-18313){: external}, [CVE-2026-19630](https://nvd.nist.gov/vuln/detail/cve-2026-19630){: external}, [CVE-2026-31911](https://nvd.nist.gov/vuln/detail/cve-2026-31911){: external}, [CVE-2026-31912](https://nvd.nist.gov/vuln/detail/cve-2026-31912){: external}, [CVE-2026-49264](https://nvd.nist.gov/vuln/detail/cve-2026-49264){: external}, [CVE-2026-49265](https://nvd.nist.gov/vuln/detail/cve-2026-49265){: external}, [CVE-2026-6244](https://nvd.nist.gov/vuln/detail/cve-2026-6244){: external}, [CVE-2026-6554](https://nvd.nist.gov/vuln/detail/cve-2026-6554){: external}, [CVE-2026-71199](https://nvd.nist.gov/vuln/detail/cve-2026-71199){: external}, [CVE-2026-71200](https://nvd.nist.gov/vuln/detail/cve-2026-71200){: external}, [CVE-2026-77214](https://nvd.nist.gov/vuln/detail/cve-2026-77214){: external}, [CVE-2026-79655](https://nvd.nist.gov/vuln/detail/cve-2026-79655){: external}, [CVE-2026-82560](https://nvd.nist.gov/vuln/detail/cve-2026-82560){: external}, [CVE-2026-86145](https://nvd.nist.gov/vuln/detail/cve-2026-86145){: external}, [CVE-2026-89156](https://nvd.nist.gov/vuln/detail/cve-2026-89156){: external}, [CVE-2026-89157](https://nvd.nist.gov/vuln/detail/cve-2026-89157){: external}, [CVE-2026-89158](https://nvd.nist.gov/vuln/detail/cve-2026-89158){: external}, [CVE-2026-89160](https://nvd.nist.gov/vuln/detail/cve-2026-89160){: external}, [CVE-2026-89161](https://nvd.nist.gov/vuln/detail/cve-2026-89161){: external}, [CVE-2026-93990](https://nvd.nist.gov/vuln/detail/cve-2026-93990){: external}, [CVE-2026-94300](https://nvd.nist.gov/vuln/detail/cve-2026-94300){: external}, [CVE-2026-96888](https://nvd.nist.gov/vuln/detail/cve-2026-96888){: external}, [CVE-2026-97313](https://nvd.nist.gov/vuln/detail/cve-2026-97313){: external} |
| Nvidia CUDA | Driver: 580.196.11 <br/> Toolkit: 12.6.3 <br/> NVIDIA Fabric Manager: 580.196.11 | |
{: caption="Worker image v1.0.400" caption-side="bottom"}
{: #fleets-worker-boms-v1_0_400-component-table}


### Worker image `v1.0.397`, released 09 November 2026
{: #fleets-worker-boms-v1_0_397}

The following table shows the components included in the {{site.data.keyword.codeengineshort}} fleet worker image v1.0.397.
{: shortdesc}

| Component | Version | Description |
| ---- | ---- | ---- |
| UBUNTU_24_04 | Kernel: 6.8.0-1067 <br/> podman: 4.9.3 <br/> s3fs: 1.93 | Resolves the following CVEs: <br/> [CVE-2026-103111](https://nvd.nist.gov/vuln/detail/cve-2026-103111){: external}, [CVE-2026-106454](https://nvd.nist.gov/vuln/detail/cve-2026-106454){: external}, [CVE-2026-109518](https://nvd.nist.gov/vuln/detail/cve-2026-109518){: external}, [CVE-2026-110602](https://nvd.nist.gov/vuln/detail/cve-2026-110602){: external}, [CVE-2026-19630](https://nvd.nist.gov/vuln/detail/cve-2026-19630){: external}, [CVE-2026-86145](https://nvd.nist.gov/vuln/detail/cve-2026-86145){: external}, [CVE-2026-89156](https://nvd.nist.gov/vuln/detail/cve-2026-89156){: external}, [CVE-2026-89157](https://nvd.nist.gov/vuln/detail/cve-2026-89157){: external}, [CVE-2026-89158](https://nvd.nist.gov/vuln/detail/cve-2026-89158){: external}, [CVE-2026-89160](https://nvd.nist.gov/vuln/detail/cve-2026-89160){: external}, [CVE-2026-89161](https://nvd.nist.gov/vuln/detail/cve-2026-89161){: external}, [CVE-2026-94300](https://nvd.nist.gov/vuln/detail/cve-2026-94300){: external}, [CVE-2026-96888](https://nvd.nist.gov/vuln/detail/cve-2026-96888){: external}, [CVE-2026-97313](https://nvd.nist.gov/vuln/detail/cve-2026-97313){: external} |
| Nvidia CUDA | Driver: 580.196.07 <br/> Toolkit: 12.6.3 <br/> NVIDIA Fabric Manager: 580.196.07 | |
{: caption="Worker image v1.0.397" caption-side="bottom"}
{: #fleets-worker-boms-v1_0_397-component-table}


### Worker image `v1.0.393`, released 03 November 2026
{: #fleets-worker-boms-v1_0_393}

The following table shows the components included in the {{site.data.keyword.codeengineshort}} fleet worker image v1.0.393.
{: shortdesc}

| Component | Version | Description |
| ---- | ---- | ---- |
| UBUNTU_24_04 | Kernel: 6.8.0-1067 <br/> podman: 4.9.3 <br/> s3fs: 1.93 | Resolves the following CVEs: <br/> [CVE-2026-111497](https://nvd.nist.gov/vuln/detail/cve-2026-111497){: external}, [CVE-2026-85091](https://nvd.nist.gov/vuln/detail/cve-2026-85091){: external} |
| Nvidia CUDA | Driver: 580.196.07 <br/> Toolkit: 12.6.3 <br/> NVIDIA Fabric Manager: 580.196.07 | |
{: caption="Worker image v1.0.393" caption-side="bottom"}
{: #fleets-worker-boms-v1_0_393-component-table}


### Worker image `v1.0.388`, released 02 November 2026
{: #fleets-worker-boms-v1_0_388}

The following table shows the components included in the {{site.data.keyword.codeengineshort}} fleet worker image v1.0.388.
{: shortdesc}

| Component | Version | Description |
| ---- | ---- | ---- |
| UBUNTU_24_04 | Kernel: 6.8.0-1067 <br/> podman: 4.9.3 <br/> s3fs: 1.93 | Resolves the following CVEs: <br/> [CVE-2026-111497](https://nvd.nist.gov/vuln/detail/cve-2026-111497){: external}, [CVE-2026-85091](https://nvd.nist.gov/vuln/detail/cve-2026-85091){: external} |
| Nvidia CUDA | Driver: 580.196.07 <br/> Toolkit: 12.6.3 <br/> NVIDIA Fabric Manager: 580.196.07 | |
{: caption="Worker image v1.0.388" caption-side="bottom"}
{: #fleets-worker-boms-v1_0_388-component-table}


### Worker image `v1.0.384`, released 26 October 2026
{: #fleets-worker-boms-v1_0_384}

The following table shows the components included in the {{site.data.keyword.codeengineshort}} fleet worker image v1.0.384.
{: shortdesc}

| Component | Version | Description |
| ---- | ---- | ---- |
| UBUNTU_24_04 | Kernel: 6.8.0-1067 <br/> podman: 4.9.3 <br/> s3fs: 1.93 | Resolves the following CVEs: <br/> [CVE-2026-101917](https://nvd.nist.gov/vuln/detail/cve-2026-101917){: external}, [CVE-2026-101918](https://nvd.nist.gov/vuln/detail/cve-2026-101918){: external}, [CVE-2026-102274](https://nvd.nist.gov/vuln/detail/cve-2026-102274){: external}, [CVE-2026-102275](https://nvd.nist.gov/vuln/detail/cve-2026-102275){: external} |
| Nvidia CUDA | Driver: 580.196.07 <br/> Toolkit: 12.6.3 <br/> NVIDIA Fabric Manager: 580.196.07 | |
{: caption="Worker image v1.0.384" caption-side="bottom"}
{: #fleets-worker-boms-v1_0_384-component-table}


### Worker image `v1.0.378`, released 19 October 2026
{: #fleets-worker-boms-v1_0_378}

The following table shows the components included in the {{site.data.keyword.codeengineshort}} fleet worker image v1.0.378.
{: shortdesc}

| Component | Version | Description |
| ---- | ---- | ---- |
| UBUNTU_24_04 | Kernel: 6.8.0-1067 <br/> podman: 4.9.3 <br/> s3fs: 1.93 | Resolves the following CVEs: <br/> [CVE-2026-102267](https://nvd.nist.gov/vuln/detail/cve-2026-102267){: external}, [CVE-2026-102268](https://nvd.nist.gov/vuln/detail/cve-2026-102268){: external}, [CVE-2026-102271](https://nvd.nist.gov/vuln/detail/cve-2026-102271){: external}, [CVE-2026-102272](https://nvd.nist.gov/vuln/detail/cve-2026-102272){: external}, [CVE-2026-102273](https://nvd.nist.gov/vuln/detail/cve-2026-102273){: external}, [CVE-2026-106552](https://nvd.nist.gov/vuln/detail/cve-2026-106552){: external}, [CVE-2026-106553](https://nvd.nist.gov/vuln/detail/cve-2026-106553){: external}, [CVE-2026-106555](https://nvd.nist.gov/vuln/detail/cve-2026-106555){: external}, [CVE-2026-106582](https://nvd.nist.gov/vuln/detail/cve-2026-106582){: external}, [CVE-2026-106583](https://nvd.nist.gov/vuln/detail/cve-2026-106583){: external}, [CVE-2026-106584](https://nvd.nist.gov/vuln/detail/cve-2026-106584){: external}, [CVE-2026-106585](https://nvd.nist.gov/vuln/detail/cve-2026-106585){: external}, [CVE-2026-106586](https://nvd.nist.gov/vuln/detail/cve-2026-106586){: external}, [CVE-2026-106587](https://nvd.nist.gov/vuln/detail/cve-2026-106587){: external}, [CVE-2026-19033](https://nvd.nist.gov/vuln/detail/cve-2026-19033){: external}, [CVE-2026-19662](https://nvd.nist.gov/vuln/detail/cve-2026-19662){: external}, [CVE-2026-19666](https://nvd.nist.gov/vuln/detail/cve-2026-19666){: external}, [CVE-2026-19667](https://nvd.nist.gov/vuln/detail/cve-2026-19667){: external}, [CVE-2026-19941](https://nvd.nist.gov/vuln/detail/cve-2026-19941){: external}, [CVE-2026-75029](https://nvd.nist.gov/vuln/detail/cve-2026-75029){: external}, [CVE-2026-76781](https://nvd.nist.gov/vuln/detail/cve-2026-76781){: external}, [CVE-2026-77119](https://nvd.nist.gov/vuln/detail/cve-2026-77119){: external}, [CVE-2026-78301](https://nvd.nist.gov/vuln/detail/cve-2026-78301){: external}, [CVE-2026-80274](https://nvd.nist.gov/vuln/detail/cve-2026-80274){: external}, [CVE-2026-81563](https://nvd.nist.gov/vuln/detail/cve-2026-81563){: external}, [CVE-2026-81736](https://nvd.nist.gov/vuln/detail/cve-2026-81736){: external}, [CVE-2026-86138](https://nvd.nist.gov/vuln/detail/cve-2026-86138){: external}, [CVE-2026-86142](https://nvd.nist.gov/vuln/detail/cve-2026-86142){: external}, [CVE-2026-86143](https://nvd.nist.gov/vuln/detail/cve-2026-86143){: external}, [CVE-2026-86144](https://nvd.nist.gov/vuln/detail/cve-2026-86144){: external}, [CVE-2026-86409](https://nvd.nist.gov/vuln/detail/cve-2026-86409){: external}, [CVE-2026-86414](https://nvd.nist.gov/vuln/detail/cve-2026-86414){: external}, [CVE-2026-87862](https://nvd.nist.gov/vuln/detail/cve-2026-87862){: external}, [CVE-2026-87863](https://nvd.nist.gov/vuln/detail/cve-2026-87863){: external}, [CVE-2026-87864](https://nvd.nist.gov/vuln/detail/cve-2026-87864){: external}, [CVE-2026-92388](https://nvd.nist.gov/vuln/detail/cve-2026-92388){: external}, [CVE-2026-92389](https://nvd.nist.gov/vuln/detail/cve-2026-92389){: external}, [CVE-2026-92391](https://nvd.nist.gov/vuln/detail/cve-2026-92391){: external}, [CVE-2026-94266](https://nvd.nist.gov/vuln/detail/cve-2026-94266){: external}, [CVE-2026-97688](https://nvd.nist.gov/vuln/detail/cve-2026-97688){: external}, [CVE-2026-97689](https://nvd.nist.gov/vuln/detail/cve-2026-97689){: external} |
| Nvidia CUDA | Driver: 580.178.04 <br/> Toolkit: 12.6.3 <br/> NVIDIA Fabric Manager: 580.178.04 | |
{: caption="Worker image v1.0.378" caption-side="bottom"}
{: #fleets-worker-boms-v1_0_378-component-table}


### Worker image `v1.0.372`, released 12 October 2026
{: #fleets-worker-boms-v1_0_372}

The following table shows the components included in the {{site.data.keyword.codeengineshort}} fleet worker image v1.0.372.
{: shortdesc}

| Component | Version | Description |
| ---- | ---- | ---- |
| UBUNTU_24_04 | Kernel: 6.8.0-1066 <br/> podman: 4.9.3 <br/> s3fs: 1.93 | Resolves the following CVEs: <br/> [CVE-2022-4968](https://nvd.nist.gov/vuln/detail/cve-2022-4968){: external}, [CVE-2025-59375](https://nvd.nist.gov/vuln/detail/cve-2025-59375){: external}, [CVE-2026-0799](https://nvd.nist.gov/vuln/detail/cve-2026-0799){: external}, [CVE-2026-13608](https://nvd.nist.gov/vuln/detail/cve-2026-13608){: external}, [CVE-2026-15588](https://nvd.nist.gov/vuln/detail/cve-2026-15588){: external}, [CVE-2026-15816](https://nvd.nist.gov/vuln/detail/cve-2026-15816){: external}, [CVE-2026-16118](https://nvd.nist.gov/vuln/detail/cve-2026-16118){: external}, [CVE-2026-16313](https://nvd.nist.gov/vuln/detail/cve-2026-16313){: external}, [CVE-2026-16517](https://nvd.nist.gov/vuln/detail/cve-2026-16517){: external}, [CVE-2026-18924](https://nvd.nist.gov/vuln/detail/cve-2026-18924){: external}, [CVE-2026-25645](https://nvd.nist.gov/vuln/detail/cve-2026-25645){: external}, [CVE-2026-32776](https://nvd.nist.gov/vuln/detail/cve-2026-32776){: external}, [CVE-2026-32777](https://nvd.nist.gov/vuln/detail/cve-2026-32777){: external}, [CVE-2026-32778](https://nvd.nist.gov/vuln/detail/cve-2026-32778){: external}, [CVE-2026-35189](https://nvd.nist.gov/vuln/detail/cve-2026-35189){: external}, [CVE-2026-41080](https://nvd.nist.gov/vuln/detail/cve-2026-41080){: external}, [CVE-2026-45186](https://nvd.nist.gov/vuln/detail/cve-2026-45186){: external}, [CVE-2026-46675](https://nvd.nist.gov/vuln/detail/cve-2026-46675){: external}, [CVE-2026-48522](https://nvd.nist.gov/vuln/detail/cve-2026-48522){: external}, [CVE-2026-48524](https://nvd.nist.gov/vuln/detail/cve-2026-48524){: external}, [CVE-2026-48525](https://nvd.nist.gov/vuln/detail/cve-2026-48525){: external}, [CVE-2026-48526](https://nvd.nist.gov/vuln/detail/cve-2026-48526){: external}, [CVE-2026-50219](https://nvd.nist.gov/vuln/detail/cve-2026-50219){: external}, [CVE-2026-54872](https://nvd.nist.gov/vuln/detail/cve-2026-54872){: external}, [CVE-2026-55995](https://nvd.nist.gov/vuln/detail/cve-2026-55995){: external}, [CVE-2026-56131](https://nvd.nist.gov/vuln/detail/cve-2026-56131){: external}, [CVE-2026-56132](https://nvd.nist.gov/vuln/detail/cve-2026-56132){: external}, [CVE-2026-56403](https://nvd.nist.gov/vuln/detail/cve-2026-56403){: external}, [CVE-2026-56404](https://nvd.nist.gov/vuln/detail/cve-2026-56404){: external}, [CVE-2026-56405](https://nvd.nist.gov/vuln/detail/cve-2026-56405){: external}, [CVE-2026-56406](https://nvd.nist.gov/vuln/detail/cve-2026-56406){: external}, [CVE-2026-56407](https://nvd.nist.gov/vuln/detail/cve-2026-56407){: external}, [CVE-2026-56408](https://nvd.nist.gov/vuln/detail/cve-2026-56408){: external}, [CVE-2026-56409](https://nvd.nist.gov/vuln/detail/cve-2026-56409){: external}, [CVE-2026-56410](https://nvd.nist.gov/vuln/detail/cve-2026-56410){: external}, [CVE-2026-56411](https://nvd.nist.gov/vuln/detail/cve-2026-56411){: external}, [CVE-2026-56412](https://nvd.nist.gov/vuln/detail/cve-2026-56412){: external}, [CVE-2026-58010](https://nvd.nist.gov/vuln/detail/cve-2026-58010){: external}, [CVE-2026-58011](https://nvd.nist.gov/vuln/detail/cve-2026-58011){: external}, [CVE-2026-58012](https://nvd.nist.gov/vuln/detail/cve-2026-58012){: external}, [CVE-2026-58013](https://nvd.nist.gov/vuln/detail/cve-2026-58013){: external}, [CVE-2026-58014](https://nvd.nist.gov/vuln/detail/cve-2026-58014){: external}, [CVE-2026-58015](https://nvd.nist.gov/vuln/detail/cve-2026-58015){: external}, [CVE-2026-58016](https://nvd.nist.gov/vuln/detail/cve-2026-58016){: external}, [CVE-2026-63387](https://nvd.nist.gov/vuln/detail/cve-2026-63387){: external}, [CVE-2026-63388](https://nvd.nist.gov/vuln/detail/cve-2026-63388){: external}, [CVE-2026-66046](https://nvd.nist.gov/vuln/detail/cve-2026-66046){: external}, [CVE-2026-6893](https://nvd.nist.gov/vuln/detail/cve-2026-6893){: external}, [CVE-2026-72522](https://nvd.nist.gov/vuln/detail/cve-2026-72522){: external}, [CVE-2026-74860](https://nvd.nist.gov/vuln/detail/cve-2026-74860){: external}, [CVE-2026-75805](https://nvd.nist.gov/vuln/detail/cve-2026-75805){: external}, [CVE-2026-75806](https://nvd.nist.gov/vuln/detail/cve-2026-75806){: external}, [CVE-2026-76641](https://nvd.nist.gov/vuln/detail/cve-2026-76641){: external}, [CVE-2026-76957](https://nvd.nist.gov/vuln/detail/cve-2026-76957){: external}, [CVE-2026-77696](https://nvd.nist.gov/vuln/detail/cve-2026-77696){: external}, [CVE-2026-78002](https://nvd.nist.gov/vuln/detail/cve-2026-78002){: external}, [CVE-2026-80230](https://nvd.nist.gov/vuln/detail/cve-2026-80230){: external}, [CVE-2026-82209](https://nvd.nist.gov/vuln/detail/cve-2026-82209){: external}, [CVE-2026-82474](https://nvd.nist.gov/vuln/detail/cve-2026-82474){: external}, [CVE-2026-84782](https://nvd.nist.gov/vuln/detail/cve-2026-84782){: external}, [CVE-2026-86140](https://nvd.nist.gov/vuln/detail/cve-2026-86140){: external}, [CVE-2026-95512](https://nvd.nist.gov/vuln/detail/cve-2026-95512){: external}, [CVE-2026-96512](https://nvd.nist.gov/vuln/detail/cve-2026-96512){: external} |
| Nvidia CUDA | Driver: 580.178.04 <br/> Toolkit: 12.6.3 <br/> NVIDIA Fabric Manager: 580.178.04 | |
{: caption="Worker image v1.0.372" caption-side="bottom"}
{: #fleets-worker-boms-v1_0_372-component-table}


### Worker image `v1.0.366`, released 05 October 2026
{: #fleets-worker-boms-v1_0_366}

The following table shows the components included in the {{site.data.keyword.codeengineshort}} fleet worker image v1.0.366.
{: shortdesc}

| Component | Version | Description |
| ---- | ---- | ---- |
| UBUNTU_24_04 | Kernel: 6.8.0-1066 <br/> podman: 4.9.3 <br/> s3fs: 1.93 | Resolves the following CVEs: <br/> [CVE-2022-4968](https://nvd.nist.gov/vuln/detail/cve-2022-4968){: external}, [CVE-2025-59375](https://nvd.nist.gov/vuln/detail/cve-2025-59375){: external}, [CVE-2026-0799](https://nvd.nist.gov/vuln/detail/cve-2026-0799){: external}, [CVE-2026-13608](https://nvd.nist.gov/vuln/detail/cve-2026-13608){: external}, [CVE-2026-15588](https://nvd.nist.gov/vuln/detail/cve-2026-15588){: external}, [CVE-2026-15816](https://nvd.nist.gov/vuln/detail/cve-2026-15816){: external}, [CVE-2026-16118](https://nvd.nist.gov/vuln/detail/cve-2026-16118){: external}, [CVE-2026-18924](https://nvd.nist.gov/vuln/detail/cve-2026-18924){: external}, [CVE-2026-25645](https://nvd.nist.gov/vuln/detail/cve-2026-25645){: external}, [CVE-2026-32776](https://nvd.nist.gov/vuln/detail/cve-2026-32776){: external}, [CVE-2026-32777](https://nvd.nist.gov/vuln/detail/cve-2026-32777){: external}, [CVE-2026-32778](https://nvd.nist.gov/vuln/detail/cve-2026-32778){: external}, [CVE-2026-35189](https://nvd.nist.gov/vuln/detail/cve-2026-35189){: external}, [CVE-2026-41080](https://nvd.nist.gov/vuln/detail/cve-2026-41080){: external}, [CVE-2026-45186](https://nvd.nist.gov/vuln/detail/cve-2026-45186){: external}, [CVE-2026-48522](https://nvd.nist.gov/vuln/detail/cve-2026-48522){: external}, [CVE-2026-48524](https://nvd.nist.gov/vuln/detail/cve-2026-48524){: external}, [CVE-2026-48525](https://nvd.nist.gov/vuln/detail/cve-2026-48525){: external}, [CVE-2026-48526](https://nvd.nist.gov/vuln/detail/cve-2026-48526){: external}, [CVE-2026-50219](https://nvd.nist.gov/vuln/detail/cve-2026-50219){: external}, [CVE-2026-54872](https://nvd.nist.gov/vuln/detail/cve-2026-54872){: external}, [CVE-2026-55995](https://nvd.nist.gov/vuln/detail/cve-2026-55995){: external}, [CVE-2026-56131](https://nvd.nist.gov/vuln/detail/cve-2026-56131){: external}, [CVE-2026-56132](https://nvd.nist.gov/vuln/detail/cve-2026-56132){: external}, [CVE-2026-56403](https://nvd.nist.gov/vuln/detail/cve-2026-56403){: external}, [CVE-2026-56404](https://nvd.nist.gov/vuln/detail/cve-2026-56404){: external}, [CVE-2026-56405](https://nvd.nist.gov/vuln/detail/cve-2026-56405){: external}, [CVE-2026-56406](https://nvd.nist.gov/vuln/detail/cve-2026-56406){: external}, [CVE-2026-56407](https://nvd.nist.gov/vuln/detail/cve-2026-56407){: external}, [CVE-2026-56408](https://nvd.nist.gov/vuln/detail/cve-2026-56408){: external}, [CVE-2026-56409](https://nvd.nist.gov/vuln/detail/cve-2026-56409){: external}, [CVE-2026-56410](https://nvd.nist.gov/vuln/detail/cve-2026-56410){: external}, [CVE-2026-56411](https://nvd.nist.gov/vuln/detail/cve-2026-56411){: external}, [CVE-2026-56412](https://nvd.nist.gov/vuln/detail/cve-2026-56412){: external}, [CVE-2026-58010](https://nvd.nist.gov/vuln/detail/cve-2026-58010){: external}, [CVE-2026-58011](https://nvd.nist.gov/vuln/detail/cve-2026-58011){: external}, [CVE-2026-58012](https://nvd.nist.gov/vuln/detail/cve-2026-58012){: external}, [CVE-2026-58013](https://nvd.nist.gov/vuln/detail/cve-2026-58013){: external}, [CVE-2026-58014](https://nvd.nist.gov/vuln/detail/cve-2026-58014){: external}, [CVE-2026-58015](https://nvd.nist.gov/vuln/detail/cve-2026-58015){: external}, [CVE-2026-58016](https://nvd.nist.gov/vuln/detail/cve-2026-58016){: external}, [CVE-2026-63387](https://nvd.nist.gov/vuln/detail/cve-2026-63387){: external}, [CVE-2026-63388](https://nvd.nist.gov/vuln/detail/cve-2026-63388){: external}, [CVE-2026-66046](https://nvd.nist.gov/vuln/detail/cve-2026-66046){: external}, [CVE-2026-6893](https://nvd.nist.gov/vuln/detail/cve-2026-6893){: external}, [CVE-2026-72522](https://nvd.nist.gov/vuln/detail/cve-2026-72522){: external}, [CVE-2026-74860](https://nvd.nist.gov/vuln/detail/cve-2026-74860){: external}, [CVE-2026-75805](https://nvd.nist.gov/vuln/detail/cve-2026-75805){: external}, [CVE-2026-75806](https://nvd.nist.gov/vuln/detail/cve-2026-75806){: external}, [CVE-2026-76641](https://nvd.nist.gov/vuln/detail/cve-2026-76641){: external}, [CVE-2026-76957](https://nvd.nist.gov/vuln/detail/cve-2026-76957){: external}, [CVE-2026-77696](https://nvd.nist.gov/vuln/detail/cve-2026-77696){: external}, [CVE-2026-78002](https://nvd.nist.gov/vuln/detail/cve-2026-78002){: external}, [CVE-2026-80230](https://nvd.nist.gov/vuln/detail/cve-2026-80230){: external}, [CVE-2026-82209](https://nvd.nist.gov/vuln/detail/cve-2026-82209){: external}, [CVE-2026-82474](https://nvd.nist.gov/vuln/detail/cve-2026-82474){: external}, [CVE-2026-84782](https://nvd.nist.gov/vuln/detail/cve-2026-84782){: external}, [CVE-2026-86140](https://nvd.nist.gov/vuln/detail/cve-2026-86140){: external} |
| Nvidia CUDA | Driver: 580.178.04 <br/> Toolkit: 12.6.3 <br/> NVIDIA Fabric Manager: 580.178.04 | |
{: caption="Worker image v1.0.366" caption-side="bottom"}
{: #fleets-worker-boms-v1_0_366-component-table}


### Worker image `v1.0.354`, released 21 September 2026
{: #fleets-worker-boms-v1_0_354}

The following table shows the components included in the {{site.data.keyword.codeengineshort}} fleet worker image v1.0.354.
{: shortdesc}

| Component | Version | Description |
| ---- | ---- | ---- |
| UBUNTU_24_04 | Kernel: 6.8.0-1064 <br/> podman: 4.9.3 <br/> s3fs: 1.93 | Resolves the following CVEs: <br/> [CVE-2026-15534](https://nvd.nist.gov/vuln/detail/cve-2026-15534){: external}, [CVE-2026-19487](https://nvd.nist.gov/vuln/detail/cve-2026-19487){: external}, [CVE-2026-39113](https://nvd.nist.gov/vuln/detail/cve-2026-39113){: external} |
| Nvidia CUDA | Driver: 580.178.04 <br/> Toolkit: 12.6.3 <br/> NVIDIA Fabric Manager: 580.178.04 | |
{: caption="Worker image v1.0.354" caption-side="bottom"}
{: #fleets-worker-boms-v1_0_354-component-table}


### Worker image `v1.0.350`, released 14 September 2026
{: #fleets-worker-boms-v1_0_350}

The following table shows the components included in the {{site.data.keyword.codeengineshort}} fleet worker image v1.0.350.
{: shortdesc}

| Component | Version | Description |
| ---- | ---- | ---- |
| UBUNTU_24_04 | Kernel: 6.8.0-1063 <br/> podman: 4.9.3 <br/> s3fs: 1.93 | Resolves the following CVEs: <br/> [CVE-2026-15308](https://nvd.nist.gov/vuln/detail/cve-2026-15308){: external}, [CVE-2026-4360](https://nvd.nist.gov/vuln/detail/cve-2026-4360){: external} |
| Nvidia CUDA | Driver: 580.178.04 <br/> Toolkit: 12.6.3 <br/> NVIDIA Fabric Manager: 580.178.04 | |
{: caption="Worker image v1.0.350" caption-side="bottom"}
{: #fleets-worker-boms-v1_0_350-component-table}


### Worker image `v1.0.340`, released 07 September 2026
{: #fleets-worker-boms-v1_0_340}

The following table shows the components included in the {{site.data.keyword.codeengineshort}} fleet worker image v1.0.340.
{: shortdesc}

| Component | Version | Description |
| ---- | ---- | ---- |
| UBUNTU_24_04 | Kernel: 6.8.0-1063 <br/> podman: 4.9.3 <br/> s3fs: 1.93 | Resolves the following CVEs: <br/> [CVE-2019-14866](https://nvd.nist.gov/vuln/detail/cve-2019-14866){: external}, [CVE-2024-2236](https://nvd.nist.gov/vuln/detail/cve-2024-2236){: external}, [CVE-2025-5278](https://nvd.nist.gov/vuln/detail/cve-2025-5278){: external}, [CVE-2025-6141](https://nvd.nist.gov/vuln/detail/cve-2025-6141){: external}, [CVE-2026-13204](https://nvd.nist.gov/vuln/detail/cve-2026-13204){: external}, [CVE-2026-13595](https://nvd.nist.gov/vuln/detail/cve-2026-13595){: external}, [CVE-2026-27171](https://nvd.nist.gov/vuln/detail/cve-2026-27171){: external}, [CVE-2026-27456](https://nvd.nist.gov/vuln/detail/cve-2026-27456){: external}, [CVE-2026-53612](https://nvd.nist.gov/vuln/detail/cve-2026-53612){: external}, [CVE-2026-53613](https://nvd.nist.gov/vuln/detail/cve-2026-53613){: external}, [CVE-2026-53614](https://nvd.nist.gov/vuln/detail/cve-2026-53614){: external}, [CVE-2026-53615](https://nvd.nist.gov/vuln/detail/cve-2026-53615){: external}, [CVE-2026-53910](https://nvd.nist.gov/vuln/detail/cve-2026-53910){: external}, [CVE-2026-54371](https://nvd.nist.gov/vuln/detail/cve-2026-54371){: external}, [CVE-2026-57062](https://nvd.nist.gov/vuln/detail/cve-2026-57062){: external}, [CVE-2026-59843](https://nvd.nist.gov/vuln/detail/cve-2026-59843){: external}, [CVE-2026-59845](https://nvd.nist.gov/vuln/detail/cve-2026-59845){: external}, [CVE-2026-59846](https://nvd.nist.gov/vuln/detail/cve-2026-59846){: external}, [CVE-2026-59847](https://nvd.nist.gov/vuln/detail/cve-2026-59847){: external}, [CVE-2026-59848](https://nvd.nist.gov/vuln/detail/cve-2026-59848){: external}, [CVE-2026-59850](https://nvd.nist.gov/vuln/detail/cve-2026-59850){: external}, [CVE-2026-59884](https://nvd.nist.gov/vuln/detail/cve-2026-59884){: external}, [CVE-2026-59885](https://nvd.nist.gov/vuln/detail/cve-2026-59885){: external}, [CVE-2026-59886](https://nvd.nist.gov/vuln/detail/cve-2026-59886){: external}, [CVE-2026-63381](https://nvd.nist.gov/vuln/detail/cve-2026-63381){: external}, [CVE-2026-63382](https://nvd.nist.gov/vuln/detail/cve-2026-63382){: external}, [CVE-2026-63383](https://nvd.nist.gov/vuln/detail/cve-2026-63383){: external}, [CVE-2026-63384](https://nvd.nist.gov/vuln/detail/cve-2026-63384){: external}, [CVE-2026-63385](https://nvd.nist.gov/vuln/detail/cve-2026-63385){: external}, [CVE-2026-66484](https://nvd.nist.gov/vuln/detail/cve-2026-66484){: external}, [CVE-2026-66485](https://nvd.nist.gov/vuln/detail/cve-2026-66485){: external}, [CVE-2026-66486](https://nvd.nist.gov/vuln/detail/cve-2026-66486){: external}, [CVE-2026-73281](https://nvd.nist.gov/vuln/detail/cve-2026-73281){: external}, [CVE-2026-73282](https://nvd.nist.gov/vuln/detail/cve-2026-73282){: external}, [CVE-2026-73283](https://nvd.nist.gov/vuln/detail/cve-2026-73283){: external}, [CVE-2026-7867](https://nvd.nist.gov/vuln/detail/cve-2026-7867){: external} |
| Nvidia CUDA | Driver: 580.178.04 <br/> Toolkit: 12.6.3 <br/> NVIDIA Fabric Manager: 580.178.04 | |
{: caption="Worker image v1.0.340" caption-side="bottom"}
{: #fleets-worker-boms-v1_0_340-component-table}


### Worker image `v1.0.333`, released 31 August 2026
{: #fleets-worker-boms-v1_0_333}

The following table shows the components included in the {{site.data.keyword.codeengineshort}} fleet worker image v1.0.333.
{: shortdesc}

| Component | Version | Description |
| ---- | ---- | ---- |
| UBUNTU_24_04 | Kernel: 6.8.0-1063 <br/> podman: 4.9.3 <br/> s3fs: 1.93 | Resolves the following CVEs: <br/> [CVE-2025-15649](https://nvd.nist.gov/vuln/detail/cve-2025-15649){: external}, [CVE-2026-12087](https://nvd.nist.gov/vuln/detail/cve-2026-12087){: external}, [CVE-2026-13221](https://nvd.nist.gov/vuln/detail/cve-2026-13221){: external}, [CVE-2026-13757](https://nvd.nist.gov/vuln/detail/cve-2026-13757){: external}, [CVE-2026-18938](https://nvd.nist.gov/vuln/detail/cve-2026-18938){: external}, [CVE-2026-48959](https://nvd.nist.gov/vuln/detail/cve-2026-48959){: external}, [CVE-2026-48962](https://nvd.nist.gov/vuln/detail/cve-2026-48962){: external}, [CVE-2026-54874](https://nvd.nist.gov/vuln/detail/cve-2026-54874){: external}, [CVE-2026-57432](https://nvd.nist.gov/vuln/detail/cve-2026-57432){: external}, [CVE-2026-57433](https://nvd.nist.gov/vuln/detail/cve-2026-57433){: external}, [CVE-2026-63072](https://nvd.nist.gov/vuln/detail/cve-2026-63072){: external}, [CVE-2026-63074](https://nvd.nist.gov/vuln/detail/cve-2026-63074){: external}, [CVE-2026-63076](https://nvd.nist.gov/vuln/detail/cve-2026-63076){: external}, [CVE-2026-7017](https://nvd.nist.gov/vuln/detail/cve-2026-7017){: external}, [CVE-2026-73071](https://nvd.nist.gov/vuln/detail/cve-2026-73071){: external}, [CVE-2026-73072](https://nvd.nist.gov/vuln/detail/cve-2026-73072){: external}, [CVE-2026-73073](https://nvd.nist.gov/vuln/detail/cve-2026-73073){: external}, [CVE-2026-73074](https://nvd.nist.gov/vuln/detail/cve-2026-73074){: external}, [CVE-2026-73076](https://nvd.nist.gov/vuln/detail/cve-2026-73076){: external}, [CVE-2026-73077](https://nvd.nist.gov/vuln/detail/cve-2026-73077){: external}, [CVE-2026-73078](https://nvd.nist.gov/vuln/detail/cve-2026-73078){: external}, [CVE-2026-75803](https://nvd.nist.gov/vuln/detail/cve-2026-75803){: external}, [CVE-2026-8932](https://nvd.nist.gov/vuln/detail/cve-2026-8932){: external}, [CVE-2026-9538](https://nvd.nist.gov/vuln/detail/cve-2026-9538){: external} |
| Nvidia CUDA | Driver: 580.178.04 <br/> Toolkit: 12.6.3 <br/> NVIDIA Fabric Manager: 580.178.04 | |
{: caption="Worker image v1.0.333" caption-side="bottom"}
{: #fleets-worker-boms-v1_0_333-component-table}


### Worker image `v1.0.323`, released 24 August 2026
{: #fleets-worker-boms-v1_0_323}

The following table shows the components included in the {{site.data.keyword.codeengineshort}} fleet worker image v1.0.323.
{: shortdesc}

| Component | Version | Description |
| ---- | ---- | ---- |
| UBUNTU_24_04 | Kernel: 6.8.0-1062 <br/> podman: 4.9.3 <br/> s3fs: 1.93 | Resolves the following CVEs: <br/> [CVE-2026-10723](https://nvd.nist.gov/vuln/detail/cve-2026-10723){: external}, [CVE-2026-10822](https://nvd.nist.gov/vuln/detail/cve-2026-10822){: external}, [CVE-2026-11331](https://nvd.nist.gov/vuln/detail/cve-2026-11331){: external}, [CVE-2026-11622](https://nvd.nist.gov/vuln/detail/cve-2026-11622){: external}, [CVE-2026-11721](https://nvd.nist.gov/vuln/detail/cve-2026-11721){: external}, [CVE-2026-11856](https://nvd.nist.gov/vuln/detail/cve-2026-11856){: external}, [CVE-2026-12617](https://nvd.nist.gov/vuln/detail/cve-2026-12617){: external}, [CVE-2026-13321](https://nvd.nist.gov/vuln/detail/cve-2026-13321){: external}, [CVE-2026-15059](https://nvd.nist.gov/vuln/detail/cve-2026-15059){: external}, [CVE-2026-16742](https://nvd.nist.gov/vuln/detail/cve-2026-16742){: external} |
| Nvidia CUDA | Driver: 580.178.04 <br/> Toolkit: 12.6.3 <br/> NVIDIA Fabric Manager: 580.178.04 | |
{: caption="Worker image v1.0.323" caption-side="bottom"}
{: #fleets-worker-boms-v1_0_323-component-table}


### Worker image `v1.0.311`, released 10 August 2026
{: #fleets-worker-boms-v1_0_311}

The following table shows the components included in the {{site.data.keyword.codeengineshort}} fleet worker image v1.0.311.
{: shortdesc}

| Component | Version | Description |
| ---- | ---- | ---- |
| UBUNTU_24_04 | Kernel: 6.8.0-1062 <br/> podman: 4.9.3 <br/> s3fs: 1.93 | Resolves the following CVEs: <br/> N/A |
| Nvidia CUDA | Driver: 580.178.04 <br/> Toolkit: 12.6.3 <br/> NVIDIA Fabric Manager: 580.178.04 | |
{: caption="Worker image v1.0.311" caption-side="bottom"}
{: #fleets-worker-boms-v1_0_311-component-table}


### Worker image `v1.0.304`, released 03 August 2026
{: #fleets-worker-boms-v1_0_304}

The following table shows the components included in the {{site.data.keyword.codeengineshort}} fleet worker image v1.0.304.
{: shortdesc}

| Component | Version | Description |
| ---- | ---- | ---- |
| UBUNTU_24_04 | Kernel: 6.8.0-1061 <br/> podman: 4.9.3 <br/> s3fs: 1.93 | Resolves the following CVEs: <br/> [CVE-2026-54411](https://nvd.nist.gov/vuln/detail/cve-2026-54411){: external}, [CVE-2026-61548](https://nvd.nist.gov/vuln/detail/cve-2026-61548){: external} |
| Nvidia CUDA | Driver: 580.173.02 <br/> Toolkit: 12.6.3 <br/> NVIDIA Fabric Manager: 580.173.02 | |
{: caption="Worker image v1.0.304" caption-side="bottom"}
{: #fleets-worker-boms-v1_0_304-component-table}


### Worker image `v1.0.298`, released 27 July 2026
{: #fleets-worker-boms-v1_0_298}

The following table shows the components included in the {{site.data.keyword.codeengineshort}} fleet worker image v1.0.298.
{: shortdesc}

| Component | Version | Description |
| ---- | ---- | ---- |
| UBUNTU_24_04 | Kernel: 6.8.0-1060 <br/> podman: 4.9.3 <br/> s3fs: 1.93 | Resolves the following CVEs: <br/> [CVE-2024-5300](https://nvd.nist.gov/vuln/detail/cve-2024-5300){: external}, [CVE-2026-11386](https://nvd.nist.gov/vuln/detail/cve-2026-11386){: external}, [CVE-2026-11850](https://nvd.nist.gov/vuln/detail/cve-2026-11850){: external}, [CVE-2026-12391](https://nvd.nist.gov/vuln/detail/cve-2026-12391){: external}, [CVE-2026-14164](https://nvd.nist.gov/vuln/detail/cve-2026-14164){: external}, [CVE-2026-15146](https://nvd.nist.gov/vuln/detail/cve-2026-15146){: external}, [CVE-2026-15226](https://nvd.nist.gov/vuln/detail/cve-2026-15226){: external}, [CVE-2026-4035](https://nvd.nist.gov/vuln/detail/cve-2026-4035){: external}, [CVE-2026-40355](https://nvd.nist.gov/vuln/detail/cve-2026-40355){: external}, [CVE-2026-40356](https://nvd.nist.gov/vuln/detail/cve-2026-40356){: external}, [CVE-2026-40467](https://nvd.nist.gov/vuln/detail/cve-2026-40467){: external}, [CVE-2026-40468](https://nvd.nist.gov/vuln/detail/cve-2026-40468){: external}, [CVE-2026-40469](https://nvd.nist.gov/vuln/detail/cve-2026-40469){: external}, [CVE-2026-42616](https://nvd.nist.gov/vuln/detail/cve-2026-42616){: external}, [CVE-2026-42617](https://nvd.nist.gov/vuln/detail/cve-2026-42617){: external}, [CVE-2026-42618](https://nvd.nist.gov/vuln/detail/cve-2026-42618){: external}, [CVE-2026-46569](https://nvd.nist.gov/vuln/detail/cve-2026-46569){: external}, [CVE-2026-46570](https://nvd.nist.gov/vuln/detail/cve-2026-46570){: external}, [CVE-2026-46571](https://nvd.nist.gov/vuln/detail/cve-2026-46571){: external}, [CVE-2026-46572](https://nvd.nist.gov/vuln/detail/cve-2026-46572){: external}, [CVE-2026-50812](https://nvd.nist.gov/vuln/detail/cve-2026-50812){: external}, [CVE-2026-50813](https://nvd.nist.gov/vuln/detail/cve-2026-50813){: external}, [CVE-2026-56135](https://nvd.nist.gov/vuln/detail/cve-2026-56135){: external}, [CVE-2026-56136](https://nvd.nist.gov/vuln/detail/cve-2026-56136){: external}, [CVE-2026-5745](https://nvd.nist.gov/vuln/detail/cve-2026-5745){: external}, [CVE-2026-8933](https://nvd.nist.gov/vuln/detail/cve-2026-8933){: external}, [CVE-2026-9494](https://nvd.nist.gov/vuln/detail/cve-2026-9494){: external} |
| Nvidia CUDA | Driver: 580.173.02 <br/> Toolkit: 12.6.3 <br/> NVIDIA Fabric Manager: 580.173.02 | |
{: caption="Worker image v1.0.298" caption-side="bottom"}
{: #fleets-worker-boms-v1_0_298-component-table}


### Worker image `v1.0.291`, released 20 July 2026
{: #fleets-worker-boms-v1_0_291}

The following table shows the components included in the {{site.data.keyword.codeengineshort}} fleet worker image v1.0.291.
{: shortdesc}

| Component | Version | Description |
| ---- | ---- | ---- |
| UBUNTU_24_04 | Kernel: 6.8.0-1060 <br/> podman: 4.9.3 <br/> s3fs: 1.93 | Resolves the following CVEs: <br/> [CVE-2026-10536](https://nvd.nist.gov/vuln/detail/cve-2026-10536){: external}, [CVE-2026-45409](https://nvd.nist.gov/vuln/detail/cve-2026-45409){: external}, [CVE-2026-58469](https://nvd.nist.gov/vuln/detail/cve-2026-58469){: external}, [CVE-2026-58470](https://nvd.nist.gov/vuln/detail/cve-2026-58470){: external}, [CVE-2026-58471](https://nvd.nist.gov/vuln/detail/cve-2026-58471){: external}, [CVE-2026-58472](https://nvd.nist.gov/vuln/detail/cve-2026-58472){: external}, [CVE-2026-59856](https://nvd.nist.gov/vuln/detail/cve-2026-59856){: external}, [CVE-2026-59857](https://nvd.nist.gov/vuln/detail/cve-2026-59857){: external}, [CVE-2026-59858](https://nvd.nist.gov/vuln/detail/cve-2026-59858){: external}, [CVE-2026-59939](https://nvd.nist.gov/vuln/detail/cve-2026-59939){: external}, [CVE-2026-59995](https://nvd.nist.gov/vuln/detail/cve-2026-59995){: external}, [CVE-2026-59996](https://nvd.nist.gov/vuln/detail/cve-2026-59996){: external}, [CVE-2026-59997](https://nvd.nist.gov/vuln/detail/cve-2026-59997){: external}, [CVE-2026-59998](https://nvd.nist.gov/vuln/detail/cve-2026-59998){: external}, [CVE-2026-59999](https://nvd.nist.gov/vuln/detail/cve-2026-59999){: external}, [CVE-2026-60000](https://nvd.nist.gov/vuln/detail/cve-2026-60000){: external}, [CVE-2026-60001](https://nvd.nist.gov/vuln/detail/cve-2026-60001){: external}, [CVE-2026-60002](https://nvd.nist.gov/vuln/detail/cve-2026-60002){: external} |
| Nvidia CUDA | Driver: 580.173.02 <br/> Toolkit: 12.6.3 <br/> NVIDIA Fabric Manager: 580.173.02 | |
{: caption="Worker image v1.0.291" caption-side="bottom"}
{: #fleets-worker-boms-v1_0_291-component-table}


### Worker image `v1.0.285`, released 13 July 2026
{: #fleets-worker-boms-v1_0_285}

The following table shows the components included in the {{site.data.keyword.codeengineshort}} fleet worker image v1.0.285.
{: shortdesc}

| Component | Version | Description |
| ---- | ---- | ---- |
| UBUNTU_24_04 | Kernel: 6.8.0-1060 <br/> podman: 4.9.3 <br/> s3fs: 1.93 | Resolves the following CVEs: <br/> [CVE-2021-4189](https://nvd.nist.gov/vuln/detail/cve-2021-4189){: external}, [CVE-2025-13462](https://nvd.nist.gov/vuln/detail/cve-2025-13462){: external}, [CVE-2025-45582](https://nvd.nist.gov/vuln/detail/cve-2025-45582){: external}, [CVE-2025-69534](https://nvd.nist.gov/vuln/detail/cve-2025-69534){: external}, [CVE-2026-1299](https://nvd.nist.gov/vuln/detail/cve-2026-1299){: external}, [CVE-2026-1502](https://nvd.nist.gov/vuln/detail/cve-2026-1502){: external}, [CVE-2026-2297](https://nvd.nist.gov/vuln/detail/cve-2026-2297){: external}, [CVE-2026-3276](https://nvd.nist.gov/vuln/detail/cve-2026-3276){: external}, [CVE-2026-3644](https://nvd.nist.gov/vuln/detail/cve-2026-3644){: external}, [CVE-2026-41991](https://nvd.nist.gov/vuln/detail/cve-2026-41991){: external}, [CVE-2026-41992](https://nvd.nist.gov/vuln/detail/cve-2026-41992){: external}, [CVE-2026-4224](https://nvd.nist.gov/vuln/detail/cve-2026-4224){: external}, [CVE-2026-4519](https://nvd.nist.gov/vuln/detail/cve-2026-4519){: external}, [CVE-2026-4786](https://nvd.nist.gov/vuln/detail/cve-2026-4786){: external}, [CVE-2026-55693](https://nvd.nist.gov/vuln/detail/cve-2026-55693){: external}, [CVE-2026-55892](https://nvd.nist.gov/vuln/detail/cve-2026-55892){: external}, [CVE-2026-55895](https://nvd.nist.gov/vuln/detail/cve-2026-55895){: external}, [CVE-2026-57452](https://nvd.nist.gov/vuln/detail/cve-2026-57452){: external}, [CVE-2026-57455](https://nvd.nist.gov/vuln/detail/cve-2026-57455){: external}, [CVE-2026-57456](https://nvd.nist.gov/vuln/detail/cve-2026-57456){: external}, [CVE-2026-6019](https://nvd.nist.gov/vuln/detail/cve-2026-6019){: external}, [CVE-2026-6100](https://nvd.nist.gov/vuln/detail/cve-2026-6100){: external}, [CVE-2026-7774](https://nvd.nist.gov/vuln/detail/cve-2026-7774){: external}, [CVE-2026-8328](https://nvd.nist.gov/vuln/detail/cve-2026-8328){: external}, [CVE-2026-9669](https://nvd.nist.gov/vuln/detail/cve-2026-9669){: external} |
| Nvidia CUDA | Driver: 580.173.02 <br/> Toolkit: 12.6.3 <br/> NVIDIA Fabric Manager: 580.173.02 | |
{: caption="Worker image v1.0.285" caption-side="bottom"}
{: #fleets-worker-boms-v1_0_285-component-table}


### Worker image `v1.0.278`, released 06 July 2026
{: #fleets-worker-boms-v1_0_278}

The following table shows the components included in the {{site.data.keyword.codeengineshort}} fleet worker image v1.0.278.
{: shortdesc}

| Component | Version | Description |
| ---- | ---- | ---- |
| UBUNTU_24_04 | Kernel: 6.8.0-1060 <br/> podman: 4.9.3 <br/> s3fs: 1.93 | Resolves the following CVEs: <br/> [CVE-2025-69720](https://nvd.nist.gov/vuln/detail/cve-2025-69720){: external}, [CVE-2026-11822](https://nvd.nist.gov/vuln/detail/cve-2026-11822){: external}, [CVE-2026-11824](https://nvd.nist.gov/vuln/detail/cve-2026-11824){: external}, [CVE-2026-12318](https://nvd.nist.gov/vuln/detail/cve-2026-12318){: external}, [CVE-2026-42496](https://nvd.nist.gov/vuln/detail/cve-2026-42496){: external}, [CVE-2026-5704](https://nvd.nist.gov/vuln/detail/cve-2026-5704){: external}, [CVE-2026-58055](https://nvd.nist.gov/vuln/detail/cve-2026-58055){: external}, [CVE-2026-6653](https://nvd.nist.gov/vuln/detail/cve-2026-6653){: external}, [CVE-2026-8286](https://nvd.nist.gov/vuln/detail/cve-2026-8286){: external}, [CVE-2026-8376](https://nvd.nist.gov/vuln/detail/cve-2026-8376){: external}, [CVE-2026-8458](https://nvd.nist.gov/vuln/detail/cve-2026-8458){: external}, [CVE-2026-8924](https://nvd.nist.gov/vuln/detail/cve-2026-8924){: external}, [CVE-2026-8925](https://nvd.nist.gov/vuln/detail/cve-2026-8925){: external}, [CVE-2026-8927](https://nvd.nist.gov/vuln/detail/cve-2026-8927){: external}, [CVE-2026-9547](https://nvd.nist.gov/vuln/detail/cve-2026-9547){: external} |
| Nvidia CUDA | Driver: 580.173.02 <br/> Toolkit: 12.6.3 <br/> NVIDIA Fabric Manager: 580.173.02 | |
{: caption="Worker image v1.0.278" caption-side="bottom"}
{: #fleets-worker-boms-v1_0_278-component-table}


### Worker image `v1.0.264`, released 22 June 2026
{: #fleets-worker-boms-v1_0_264}

The following table shows the components included in the {{site.data.keyword.codeengineshort}} fleet worker image v1.0.264.
{: shortdesc}

| Component | Version | Description |
| ---- | ---- | ---- |
| UBUNTU_24_04 | Kernel: 6.8.0-1057 <br/> podman: 4.9.3 <br/> s3fs: 1.93 | Resolves the following CVEs: <br/> [CVE-2026-47162](https://nvd.nist.gov/vuln/detail/cve-2026-47162){: external}, [CVE-2026-47167](https://nvd.nist.gov/vuln/detail/cve-2026-47167){: external}, [CVE-2026-52858](https://nvd.nist.gov/vuln/detail/cve-2026-52858){: external}, [CVE-2026-52859](https://nvd.nist.gov/vuln/detail/cve-2026-52859){: external}, [CVE-2026-52860](https://nvd.nist.gov/vuln/detail/cve-2026-52860){: external} |
| Nvidia CUDA | Driver: 580.167.08 <br/> Toolkit: 12.6.3 <br/> NVIDIA Fabric Manager: 580.167.08 | |
{: caption="Worker image v1.0.264" caption-side="bottom"}
{: #fleets-worker-boms-v1_0_264-component-table}


### Worker image `v1.0.259`, released 15 June 2026
{: #fleets-worker-boms-v1_0_259}

The following table shows the components included in the {{site.data.keyword.codeengineshort}} fleet worker image v1.0.259.
{: shortdesc}

| Component | Version | Description |
| ---- | ---- | ---- |
| UBUNTU_24_04 | Kernel: 6.8.0-1057 <br/> podman: 4.9.3 <br/> s3fs: 1.93 | Resolves the following CVEs: <br/> [CVE-2026-28372](https://nvd.nist.gov/vuln/detail/cve-2026-28372){: external}, [CVE-2026-32746](https://nvd.nist.gov/vuln/detail/cve-2026-32746){: external}, [CVE-2026-32772](https://nvd.nist.gov/vuln/detail/cve-2026-32772){: external}, [CVE-2026-34180](https://nvd.nist.gov/vuln/detail/cve-2026-34180){: external}, [CVE-2026-34182](https://nvd.nist.gov/vuln/detail/cve-2026-34182){: external}, [CVE-2026-40226](https://nvd.nist.gov/vuln/detail/cve-2026-40226){: external}, [CVE-2026-42766](https://nvd.nist.gov/vuln/detail/cve-2026-42766){: external}, [CVE-2026-42767](https://nvd.nist.gov/vuln/detail/cve-2026-42767){: external}, [CVE-2026-42770](https://nvd.nist.gov/vuln/detail/cve-2026-42770){: external}, [CVE-2026-43961](https://nvd.nist.gov/vuln/detail/cve-2026-43961){: external}, [CVE-2026-45445](https://nvd.nist.gov/vuln/detail/cve-2026-45445){: external}, [CVE-2026-45446](https://nvd.nist.gov/vuln/detail/cve-2026-45446){: external}, [CVE-2026-45447](https://nvd.nist.gov/vuln/detail/cve-2026-45447){: external}, [CVE-2026-46483](https://nvd.nist.gov/vuln/detail/cve-2026-46483){: external}, [CVE-2026-6842](https://nvd.nist.gov/vuln/detail/cve-2026-6842){: external}, [CVE-2026-6843](https://nvd.nist.gov/vuln/detail/cve-2026-6843){: external}, [CVE-2026-7383](https://nvd.nist.gov/vuln/detail/cve-2026-7383){: external}, [CVE-2026-9076](https://nvd.nist.gov/vuln/detail/cve-2026-9076){: external} |
| Nvidia CUDA | Driver: 580.159.04 <br/> Toolkit: 12.6.3 <br/> NVIDIA Fabric Manager: 580.159.04 | |
{: caption="Worker image v1.0.259" caption-side="bottom"}
{: #fleets-worker-boms-v1_0_259-component-table}


### Worker image `v1.0.254`, released 08 June 2026
{: #fleets-worker-boms-v1_0_254}

The following table shows the components included in the {{site.data.keyword.codeengineshort}} fleet worker image v1.0.254.
{: shortdesc}

| Component | Version | Description |
| ---- | ---- | ---- |
| UBUNTU_24_04 | Kernel: 6.8.0-1057 <br/> podman: 4.9.3 <br/> s3fs: 1.93 | Resolves the following CVEs: <br/> [CVE-2026-34743](https://nvd.nist.gov/vuln/detail/cve-2026-34743){: external}, [CVE-2026-41989](https://nvd.nist.gov/vuln/detail/cve-2026-41989){: external}, [CVE-2026-42304](https://nvd.nist.gov/vuln/detail/cve-2026-42304){: external}, [CVE-2026-42307](https://nvd.nist.gov/vuln/detail/cve-2026-42307){: external}, [CVE-2026-44431](https://nvd.nist.gov/vuln/detail/cve-2026-44431){: external}, [CVE-2026-44656](https://nvd.nist.gov/vuln/detail/cve-2026-44656){: external}, [CVE-2026-45130](https://nvd.nist.gov/vuln/detail/cve-2026-45130){: external} |
| Nvidia CUDA | Driver: 580.159.04 <br/> Toolkit: 12.6.3 <br/> NVIDIA Fabric Manager: 580.159.04 | |
{: caption="Worker image v1.0.254" caption-side="bottom"}
{: #fleets-worker-boms-v1_0_254-component-table}


### Worker image `v1.0.244`, released 01 June 2026
{: #fleets-worker-boms-v1_0_244}

The following table shows the components included in the {{site.data.keyword.codeengineshort}} fleet worker image v1.0.244.
{: shortdesc}

| Component | Version | Description |
| ---- | ---- | ---- |
| UBUNTU_24_04 | Kernel: 6.8.0-1055 <br/> podman: 4.9.3 <br/> s3fs: 1.93 | Resolves the following CVEs: <br/> [CVE-2025-10158](https://nvd.nist.gov/vuln/detail/cve-2025-10158){: external}, [CVE-2026-27135](https://nvd.nist.gov/vuln/detail/cve-2026-27135){: external}, [CVE-2026-29518](https://nvd.nist.gov/vuln/detail/cve-2026-29518){: external}, [CVE-2026-3039](https://nvd.nist.gov/vuln/detail/cve-2026-3039){: external}, [CVE-2026-33416](https://nvd.nist.gov/vuln/detail/cve-2026-33416){: external}, [CVE-2026-33636](https://nvd.nist.gov/vuln/detail/cve-2026-33636){: external}, [CVE-2026-33845](https://nvd.nist.gov/vuln/detail/cve-2026-33845){: external}, [CVE-2026-33846](https://nvd.nist.gov/vuln/detail/cve-2026-33846){: external}, [CVE-2026-34757](https://nvd.nist.gov/vuln/detail/cve-2026-34757){: external}, [CVE-2026-3592](https://nvd.nist.gov/vuln/detail/cve-2026-3592){: external}, [CVE-2026-3832](https://nvd.nist.gov/vuln/detail/cve-2026-3832){: external}, [CVE-2026-3833](https://nvd.nist.gov/vuln/detail/cve-2026-3833){: external}, [CVE-2026-41035](https://nvd.nist.gov/vuln/detail/cve-2026-41035){: external}, [CVE-2026-41411](https://nvd.nist.gov/vuln/detail/cve-2026-41411){: external}, [CVE-2026-42009](https://nvd.nist.gov/vuln/detail/cve-2026-42009){: external}, [CVE-2026-42010](https://nvd.nist.gov/vuln/detail/cve-2026-42010){: external}, [CVE-2026-42011](https://nvd.nist.gov/vuln/detail/cve-2026-42011){: external}, [CVE-2026-42012](https://nvd.nist.gov/vuln/detail/cve-2026-42012){: external}, [CVE-2026-42013](https://nvd.nist.gov/vuln/detail/cve-2026-42013){: external}, [CVE-2026-42014](https://nvd.nist.gov/vuln/detail/cve-2026-42014){: external}, [CVE-2026-42015](https://nvd.nist.gov/vuln/detail/cve-2026-42015){: external}, [CVE-2026-43617](https://nvd.nist.gov/vuln/detail/cve-2026-43617){: external}, [CVE-2026-43618](https://nvd.nist.gov/vuln/detail/cve-2026-43618){: external}, [CVE-2026-43619](https://nvd.nist.gov/vuln/detail/cve-2026-43619){: external}, [CVE-2026-43620](https://nvd.nist.gov/vuln/detail/cve-2026-43620){: external}, [CVE-2026-4424](https://nvd.nist.gov/vuln/detail/cve-2026-4424){: external}, [CVE-2026-4426](https://nvd.nist.gov/vuln/detail/cve-2026-4426){: external}, [CVE-2026-45232](https://nvd.nist.gov/vuln/detail/cve-2026-45232){: external}, [CVE-2026-5121](https://nvd.nist.gov/vuln/detail/cve-2026-5121){: external}, [CVE-2026-5260](https://nvd.nist.gov/vuln/detail/cve-2026-5260){: external}, [CVE-2026-5419](https://nvd.nist.gov/vuln/detail/cve-2026-5419){: external}, [CVE-2026-5946](https://nvd.nist.gov/vuln/detail/cve-2026-5946){: external}, [CVE-2026-5950](https://nvd.nist.gov/vuln/detail/cve-2026-5950){: external} |
| Nvidia CUDA | Driver: 580.159.04 <br/> Toolkit: 12.6.3 <br/> NVIDIA Fabric Manager: 580.159.04 | |
{: caption="Worker image v1.0.244" caption-side="bottom"}
{: #fleets-worker-boms-v1_0_244-component-table}


### Worker image `v1.0.237`, released 25 May 2026
{: #fleets-worker-boms-v1_0_237}

The following table shows the components included in the {{site.data.keyword.codeengineshort}} fleet worker image v1.0.237.
{: shortdesc}

| Component | Version | Description |
| ---- | ---- | ---- |
| UBUNTU_24_04 | Kernel: 6.8.0-1052 <br/> podman: 4.9.3 <br/> s3fs: 1.93 | Resolves the following CVEs: <br/> N/A |
| Nvidia CUDA | Driver: 580.159.04 <br/> Toolkit: 12.6.3 <br/> NVIDIA Fabric Manager: 580.159.04 | |
{: caption="Worker image v1.0.237" caption-side="bottom"}
{: #fleets-worker-boms-v1_0_237-component-table}


### Worker image `v1.0.227`, released 18 May 2026
{: #fleets-worker-boms-v1_0_227}

The following table shows the components included in the {{site.data.keyword.codeengineshort}} fleet worker image v1.0.227.
{: shortdesc}

| Component | Version | Description |
| ---- | ---- | ---- |
| UBUNTU_24_04 | Kernel: 6.8.0-1052 <br/> podman: 4.9.3 <br/> s3fs: 1.93 | Resolves the following CVEs: <br/> N/A |
| Nvidia CUDA | Driver: 580.159.04 <br/> Toolkit: 12.6.3 <br/> NVIDIA Fabric Manager: 580.159.04 | |
{: caption="Worker image v1.0.227" caption-side="bottom"}
{: #fleets-worker-boms-v1_0_227-component-table}


### Worker image `v1.0.214`, released 11 May 2026
{: #fleets-worker-boms-v1_0_214}

The following table shows the components included in the {{site.data.keyword.codeengineshort}} fleet worker image v1.0.214.
{: shortdesc}

| Component | Version | Description |
| ---- | ---- | ---- |
| UBUNTU_24_04 | Kernel: 6.8.0-1052 <br/> podman: 4.9.3 <br/> s3fs: 1.93 | Resolves the following CVEs: <br/> [CVE-2026-27135](https://nvd.nist.gov/vuln/detail/cve-2026-27135){: external}, [CVE-2026-31431](https://nvd.nist.gov/vuln/detail/cve-2026-31431){: external}, [CVE-2026-33416](https://nvd.nist.gov/vuln/detail/cve-2026-33416){: external}, [CVE-2026-33636](https://nvd.nist.gov/vuln/detail/cve-2026-33636){: external}, [CVE-2026-34757](https://nvd.nist.gov/vuln/detail/cve-2026-34757){: external}, [CVE-2026-35177](https://nvd.nist.gov/vuln/detail/cve-2026-35177){: external}, [CVE-2026-35385](https://nvd.nist.gov/vuln/detail/cve-2026-35385){: external}, [CVE-2026-35386](https://nvd.nist.gov/vuln/detail/cve-2026-35386){: external}, [CVE-2026-35387](https://nvd.nist.gov/vuln/detail/cve-2026-35387){: external}, [CVE-2026-35388](https://nvd.nist.gov/vuln/detail/cve-2026-35388){: external}, [CVE-2026-35414](https://nvd.nist.gov/vuln/detail/cve-2026-35414){: external}, [CVE-2026-39881](https://nvd.nist.gov/vuln/detail/cve-2026-39881){: external}, [CVE-2026-41411](https://nvd.nist.gov/vuln/detail/cve-2026-41411){: external}, [CVE-2026-4873](https://nvd.nist.gov/vuln/detail/cve-2026-4873){: external}, [CVE-2026-5545](https://nvd.nist.gov/vuln/detail/cve-2026-5545){: external}, [CVE-2026-5773](https://nvd.nist.gov/vuln/detail/cve-2026-5773){: external}, [CVE-2026-5958](https://nvd.nist.gov/vuln/detail/cve-2026-5958){: external}, [CVE-2026-6253](https://nvd.nist.gov/vuln/detail/cve-2026-6253){: external}, [CVE-2026-6276](https://nvd.nist.gov/vuln/detail/cve-2026-6276){: external}, [CVE-2026-6429](https://nvd.nist.gov/vuln/detail/cve-2026-6429){: external}, [CVE-2026-7168](https://nvd.nist.gov/vuln/detail/cve-2026-7168){: external} |
| Nvidia CUDA | Driver: 580.159.03 <br/> Toolkit: 12.6.3 <br/> NVIDIA Fabric Manager: 580.159.03 | |
{: caption="Worker image v1.0.214" caption-side="bottom"}
{: #fleets-worker-boms-v1_0_214-component-table}


### Worker image `v1.0.203`, released 27 April 2026
{: #fleets-worker-boms-v1_0_203}

The following table shows the components included in the {{site.data.keyword.codeengineshort}} fleet worker image v1.0.203.
{: shortdesc}

| Component | Version | Description |
| ---- | ---- | ---- |
| UBUNTU_24_04 | Kernel: 6.8.0-1051 <br/> podman: 4.9.3 <br/> s3fs: 1.93 | Resolves the following CVEs: <br/> [CVE-2023-52890](https://nvd.nist.gov/vuln/detail/cve-2023-52890){: external}, [CVE-2026-32316](https://nvd.nist.gov/vuln/detail/cve-2026-32316){: external}, [CVE-2026-33947](https://nvd.nist.gov/vuln/detail/cve-2026-33947){: external}, [CVE-2026-33948](https://nvd.nist.gov/vuln/detail/cve-2026-33948){: external}, [CVE-2026-39956](https://nvd.nist.gov/vuln/detail/cve-2026-39956){: external}, [CVE-2026-39979](https://nvd.nist.gov/vuln/detail/cve-2026-39979){: external}, [CVE-2026-40164](https://nvd.nist.gov/vuln/detail/cve-2026-40164){: external}, [CVE-2026-40706](https://nvd.nist.gov/vuln/detail/cve-2026-40706){: external}, [CVE-2026-4878](https://nvd.nist.gov/vuln/detail/cve-2026-4878){: external} |
| Nvidia CUDA | Driver: 580.126.20 <br/> Toolkit: 12.6.3 <br/> NVIDIA Fabric Manager: 580.126.20 | |
{: caption="Worker image v1.0.203" caption-side="bottom"}
{: #fleets-worker-boms-v1_0_203-component-table}


### Worker image `v1.0.197`, released 20 April 2026
{: #fleets-worker-boms-v1_0_197}

The following table shows the components included in the {{site.data.keyword.codeengineshort}} fleet worker image v1.0.197.
{: shortdesc}

| Component | Version | Description |
| ---- | ---- | ---- |
| UBUNTU_24_04 | Kernel: 6.8.0-1051 <br/> podman: 4.9.3 <br/> s3fs: 1.93 | Resolves the following CVEs: <br/> [CVE-2026-32249](https://nvd.nist.gov/vuln/detail/cve-2026-32249){: external}, [CVE-2026-33412](https://nvd.nist.gov/vuln/detail/cve-2026-33412){: external}, [CVE-2026-34982](https://nvd.nist.gov/vuln/detail/cve-2026-34982){: external} |
| Nvidia CUDA | Driver: 580.126.20 <br/> Toolkit: 12.6.3 <br/> NVIDIA Fabric Manager: 580.126.20 | |
{: caption="Worker image v1.0.197" caption-side="bottom"}
{: #fleets-worker-boms-v1_0_197-component-table}


### Worker image `v1.0.192`, released 13 April 2026
{: #fleets-worker-boms-v1_0_192}

The following table shows the components included in the {{site.data.keyword.codeengineshort}} fleet worker image v1.0.192.
{: shortdesc}

| Component | Version | Description |
| ---- | ---- | ---- |
| UBUNTU_24_04 | Kernel: 6.8.0-1050 <br/> podman: 4.9.3 <br/> s3fs: 1.93 | Resolves the following CVEs: <br/> [CVE-2025-5918](https://nvd.nist.gov/vuln/detail/cve-2025-5918){: external}, [CVE-2025-60753](https://nvd.nist.gov/vuln/detail/cve-2025-60753){: external}, [CVE-2026-28387](https://nvd.nist.gov/vuln/detail/cve-2026-28387){: external}, [CVE-2026-28388](https://nvd.nist.gov/vuln/detail/cve-2026-28388){: external}, [CVE-2026-28389](https://nvd.nist.gov/vuln/detail/cve-2026-28389){: external}, [CVE-2026-28390](https://nvd.nist.gov/vuln/detail/cve-2026-28390){: external}, [CVE-2026-30922](https://nvd.nist.gov/vuln/detail/cve-2026-30922){: external}, [CVE-2026-31789](https://nvd.nist.gov/vuln/detail/cve-2026-31789){: external}, [CVE-2026-31790](https://nvd.nist.gov/vuln/detail/cve-2026-31790){: external}, [CVE-2026-32597](https://nvd.nist.gov/vuln/detail/cve-2026-32597){: external}, [CVE-2026-4111](https://nvd.nist.gov/vuln/detail/cve-2026-4111){: external} |
| Nvidia CUDA | Driver: 580.126.20 <br/> Toolkit: 12.6.3 <br/> NVIDIA Fabric Manager: 580.126.20 | |
{: caption="Worker image v1.0.192" caption-side="bottom"}
{: #fleets-worker-boms-v1_0_192-component-table}


### Worker image `v1.0.188`, released 06 April 2026
{: #fleets-worker-boms-v1_0_188}

The following table shows the components included in the {{site.data.keyword.codeengineshort}} fleet worker image v1.0.188.
{: shortdesc}

| Component | Version | Description |
| ---- | ---- | ---- |
| UBUNTU_24_04 | Kernel: 6.8.0-1049 <br/> podman: 4.9.3 <br/> s3fs: 1.93 | Resolves the following CVEs: <br/> [CVE-2026-1519](https://nvd.nist.gov/vuln/detail/cve-2026-1519){: external}, [CVE-2026-27448](https://nvd.nist.gov/vuln/detail/cve-2026-27448){: external}, [CVE-2026-27459](https://nvd.nist.gov/vuln/detail/cve-2026-27459){: external}, [CVE-2026-29111](https://nvd.nist.gov/vuln/detail/cve-2026-29111){: external} |
| Nvidia CUDA | Driver: 580.126.20 <br/> Toolkit: 12.6.3 <br/> NVIDIA Fabric Manager: 580.126.20 | |
{: caption="Worker image v1.0.188" caption-side="bottom"}
{: #fleets-worker-boms-v1_0_188-component-table}


### Worker image `v1.0.182`, released 23 March 2026
{: #fleets-worker-boms-v1_0_182}

The following table shows the components included in the {{site.data.keyword.codeengineshort}} fleet worker image v1.0.182.
{: shortdesc}

| Component | Version | Description |
| ---- | ---- | ---- |
| UBUNTU_24_04 | Kernel: 6.8.0-1049 <br/> podman: 4.9.3 <br/> s3fs: 1.93 | Resolves the following CVEs: <br/> [CVE-2025-61984](https://nvd.nist.gov/vuln/detail/cve-2025-61984){: external}, [CVE-2025-61985](https://nvd.nist.gov/vuln/detail/cve-2025-61985){: external}, [CVE-2026-23865](https://nvd.nist.gov/vuln/detail/cve-2026-23865){: external}, [CVE-2026-25749](https://nvd.nist.gov/vuln/detail/cve-2026-25749){: external}, [CVE-2026-26007](https://nvd.nist.gov/vuln/detail/cve-2026-26007){: external}, [CVE-2026-26269](https://nvd.nist.gov/vuln/detail/cve-2026-26269){: external}, [CVE-2026-28417](https://nvd.nist.gov/vuln/detail/cve-2026-28417){: external}, [CVE-2026-28418](https://nvd.nist.gov/vuln/detail/cve-2026-28418){: external}, [CVE-2026-28419](https://nvd.nist.gov/vuln/detail/cve-2026-28419){: external}, [CVE-2026-28420](https://nvd.nist.gov/vuln/detail/cve-2026-28420){: external}, [CVE-2026-28421](https://nvd.nist.gov/vuln/detail/cve-2026-28421){: external}, [CVE-2026-28422](https://nvd.nist.gov/vuln/detail/cve-2026-28422){: external}, [CVE-2026-3497](https://nvd.nist.gov/vuln/detail/cve-2026-3497){: external}, [CVE-2026-3731](https://nvd.nist.gov/vuln/detail/cve-2026-3731){: external}, [CVE-2026-3888](https://nvd.nist.gov/vuln/detail/cve-2026-3888){: external} |
| Nvidia CUDA | Driver: 580.126.20 <br/> Toolkit: 12.6.3 <br/> NVIDIA Fabric Manager: 580.126.20 | |
{: caption="Worker image v1.0.182" caption-side="bottom"}
{: #fleets-worker-boms-v1_0_182-component-table}


### Worker image `v1.0.177`, released 16 March 2026
{: #fleets-worker-boms-v1_0_177}

The following table shows the components included in the {{site.data.keyword.codeengineshort}} fleet worker image v1.0.177.
{: shortdesc}

| Component | Version | Description |
| ---- | ---- | ---- |
| UBUNTU_24_04 | Kernel: 6.8.0-1045 <br/> podman: 4.9.3 <br/> s3fs: 1.93 | Resolves the following CVEs: <br/> [CVE-2025-0167](https://nvd.nist.gov/vuln/detail/cve-2025-0167){: external}, [CVE-2026-1965](https://nvd.nist.gov/vuln/detail/cve-2026-1965){: external}, [CVE-2026-3783](https://nvd.nist.gov/vuln/detail/cve-2026-3783){: external}, [CVE-2026-3784](https://nvd.nist.gov/vuln/detail/cve-2026-3784){: external} |
| Nvidia CUDA | Driver: 580.126.20 <br/> Toolkit: 12.6.3 <br/> NVIDIA Fabric Manager: 580.126.20 | |
{: caption="Worker image v1.0.177" caption-side="bottom"}
{: #fleets-worker-boms-v1_0_177-component-table}


### Worker image `v1.0.171`, released 09 March 2026
{: #fleets-worker-boms-v1_0_171}

The following table shows the components included in the {{site.data.keyword.codeengineshort}} fleet worker image v1.0.171.
{: shortdesc}

| Component | Version | Description |
| ---- | ---- | ---- |
| UBUNTU_24_04 | Kernel: 6.8.0-1045 <br/> podman: 4.9.3 <br/> s3fs: 1.93 | Resolves the following CVEs: <br/> [CVE-2026-2781](https://nvd.nist.gov/vuln/detail/cve-2026-2781){: external} |
| Nvidia CUDA | Driver: 580.126.20 <br/> Toolkit: 12.6.3 <br/> NVIDIA Fabric Manager: 580.126.20 | |
{: caption="Worker image v1.0.171" caption-side="bottom"}
{: #fleets-worker-boms-v1_0_171-component-table}


### Worker image `v1.0.164`, released 02 March 2026
{: #fleets-worker-boms-v1_0_164}

The following table shows the components included in the {{site.data.keyword.codeengineshort}} fleet worker image v1.0.164.
{: shortdesc}

| Component | Version | Description |
| ---- | ---- | ---- |
| UBUNTU_24_04 | Kernel: 6.8.0-1045 <br/> podman: 4.9.3 <br/> s3fs: 1.93 | Resolves the following CVEs: <br/> [CVE-2025-10148](https://nvd.nist.gov/vuln/detail/cve-2025-10148){: external}, [CVE-2025-14017](https://nvd.nist.gov/vuln/detail/cve-2025-14017){: external}, [CVE-2025-14524](https://nvd.nist.gov/vuln/detail/cve-2025-14524){: external}, [CVE-2025-14819](https://nvd.nist.gov/vuln/detail/cve-2025-14819){: external}, [CVE-2025-14831](https://nvd.nist.gov/vuln/detail/cve-2025-14831){: external}, [CVE-2025-15079](https://nvd.nist.gov/vuln/detail/cve-2025-15079){: external}, [CVE-2025-15224](https://nvd.nist.gov/vuln/detail/cve-2025-15224){: external}, [CVE-2025-8277](https://nvd.nist.gov/vuln/detail/cve-2025-8277){: external}, [CVE-2025-9820](https://nvd.nist.gov/vuln/detail/cve-2025-9820){: external}, [CVE-2026-0964](https://nvd.nist.gov/vuln/detail/cve-2026-0964){: external}, [CVE-2026-0965](https://nvd.nist.gov/vuln/detail/cve-2026-0965){: external}, [CVE-2026-0966](https://nvd.nist.gov/vuln/detail/cve-2026-0966){: external}, [CVE-2026-0967](https://nvd.nist.gov/vuln/detail/cve-2026-0967){: external}, [CVE-2026-0968](https://nvd.nist.gov/vuln/detail/cve-2026-0968){: external}, [CVE-2026-24515](https://nvd.nist.gov/vuln/detail/cve-2026-24515){: external}, [CVE-2026-25210](https://nvd.nist.gov/vuln/detail/cve-2026-25210){: external}, [CVE-2026-25646](https://nvd.nist.gov/vuln/detail/cve-2026-25646){: external} |
| Nvidia CUDA | Driver: 580.126.20 <br/> Toolkit: 12.6.3 <br/> NVIDIA Fabric Manager: 580.126.20 | |
{: caption="Worker image v1.0.164" caption-side="bottom"}
{: #fleets-worker-boms-v1_0_164-component-table}


### Worker image `v1.0.158`, released 16 February 2026
{: #fleets-worker-boms-v1_0_158}

The following table shows the components included in the {{site.data.keyword.codeengineshort}} fleet worker image v1.0.158.
{: shortdesc}

| Component | Version | Description |
| ---- | ---- | ---- |
| UBUNTU_24_04 | Kernel: 6.8.0-1043 <br/> podman: 4.9.3 <br/> s3fs: 1.93 | Resolves the following CVEs: <br/> [CVE-2025-11468](https://nvd.nist.gov/vuln/detail/cve-2025-11468){: external}, [CVE-2025-12084](https://nvd.nist.gov/vuln/detail/cve-2025-12084){: external}, [CVE-2025-13837](https://nvd.nist.gov/vuln/detail/cve-2025-13837){: external}, [CVE-2025-15282](https://nvd.nist.gov/vuln/detail/cve-2025-15282){: external}, [CVE-2025-15366](https://nvd.nist.gov/vuln/detail/cve-2025-15366){: external}, [CVE-2025-15367](https://nvd.nist.gov/vuln/detail/cve-2025-15367){: external}, [CVE-2026-0672](https://nvd.nist.gov/vuln/detail/cve-2026-0672){: external}, [CVE-2026-0865](https://nvd.nist.gov/vuln/detail/cve-2026-0865){: external}, [CVE-2026-1484](https://nvd.nist.gov/vuln/detail/cve-2026-1484){: external}, [CVE-2026-1485](https://nvd.nist.gov/vuln/detail/cve-2026-1485){: external}, [CVE-2026-1489](https://nvd.nist.gov/vuln/detail/cve-2026-1489){: external} |
| Nvidia CUDA | Driver: 580.126.16 <br/> Toolkit: 12.6.3 <br/> NVIDIA Fabric Manager: 580.126.16 | |
{: caption="Worker image v1.0.158" caption-side="bottom"}
{: #fleets-worker-boms-v1_0_158-component-table}


### Worker image `v1.0.157`, released 09 February 2026
{: #fleets-worker-boms-v1_0_157}

The following table shows the components included in the {{site.data.keyword.codeengineshort}} fleet worker image v1.0.157.
{: shortdesc}

| Component | Version | Description |
| ---- | ---- | ---- |
| UBUNTU_24_04 | Kernel: 6.8.0-1042 <br/> podman: 4.9.3 <br/> s3fs: 1.93 | Resolves the following CVEs: <br/> [CVE-2025-2816](https://nvd.nist.gov/vuln/detail/cve-2025-2816){: external}, [CVE-2025-28162](https://nvd.nist.gov/vuln/detail/cve-2025-28162){: external}, [CVE-2025-28164](https://nvd.nist.gov/vuln/detail/cve-2025-28164){: external}, [CVE-2026-24061](https://nvd.nist.gov/vuln/detail/cve-2026-24061){: external} |
| Nvidia CUDA | Driver: 580.126.09 <br/> Toolkit: 12.6.3 <br/> NVIDIA Fabric Manager: 580.126.09 | |
{: caption="Worker image v1.0.157" caption-side="bottom"}
{: #fleets-worker-boms-v1_0_157-component-table}


### Worker image `v1.0.154`, released 02 February 2026
{: #fleets-worker-boms-v1_0_154}

The following table shows the components included in the {{site.data.keyword.codeengineshort}} fleet worker image v1.0.154.
{: shortdesc}

| Component | Version | Description |
| ---- | ---- | ---- |
| UBUNTU_24_04 | Kernel: 6.8.0-1042 <br/> podman: 4.9.3 <br/> s3fs: 1.93 | Resolves the following CVEs: <br/> [CVE-2025-15467](https://nvd.nist.gov/vuln/detail/cve-2025-15467){: external}, [CVE-2025-46802](https://nvd.nist.gov/vuln/detail/cve-2025-46802){: external}, [CVE-2025-46804](https://nvd.nist.gov/vuln/detail/cve-2025-46804){: external}, [CVE-2025-46805](https://nvd.nist.gov/vuln/detail/cve-2025-46805){: external}, [CVE-2025-68160](https://nvd.nist.gov/vuln/detail/cve-2025-68160){: external}, [CVE-2025-69418](https://nvd.nist.gov/vuln/detail/cve-2025-69418){: external}, [CVE-2025-69419](https://nvd.nist.gov/vuln/detail/cve-2025-69419){: external}, [CVE-2025-69420](https://nvd.nist.gov/vuln/detail/cve-2025-69420){: external}, [CVE-2025-69421](https://nvd.nist.gov/vuln/detail/cve-2025-69421){: external}, [CVE-2025-8732](https://nvd.nist.gov/vuln/detail/cve-2025-8732){: external}, [CVE-2026-0989](https://nvd.nist.gov/vuln/detail/cve-2026-0989){: external}, [CVE-2026-0990](https://nvd.nist.gov/vuln/detail/cve-2026-0990){: external}, [CVE-2026-0992](https://nvd.nist.gov/vuln/detail/cve-2026-0992){: external}, [CVE-2026-2279](https://nvd.nist.gov/vuln/detail/cve-2026-2279){: external}, [CVE-2026-22795](https://nvd.nist.gov/vuln/detail/cve-2026-22795){: external}, [CVE-2026-22796](https://nvd.nist.gov/vuln/detail/cve-2026-22796){: external}, [CVE-2026-23490](https://nvd.nist.gov/vuln/detail/cve-2026-23490){: external} |
| Nvidia CUDA | Driver: 580.126.09 <br/> Toolkit: 12.6.3 <br/> NVIDIA Fabric Manager: 580.126.09 | |
{: caption="Worker image v1.0.154" caption-side="bottom"}
{: #fleets-worker-boms-v1_0_154-component-table}


### Worker image `v1.0.147`, released 26 January 2026
{: #fleets-worker-boms-v1_0_147}

The following table shows the components included in the {{site.data.keyword.codeengineshort}} fleet worker image v1.0.147.
{: shortdesc}

| Component | Version | Description |
| ---- | ---- | ---- |
| UBUNTU_24_04 | Kernel: 6.8.0-1042 <br/> podman: 4.9.3 <br/> s3fs: 1.93 | Resolves the following CVEs: <br/> [CVE-2026-0988](https://nvd.nist.gov/vuln/detail/cve-2026-0988){: external} |
| Nvidia CUDA | Driver: 580.126.09 <br/> Toolkit: 12.6.3 <br/> NVIDIA Fabric Manager: 580.126.09 | |
{: caption="Worker image v1.0.147" caption-side="bottom"}
{: #fleets-worker-boms-v1_0_147-component-table}


### Worker image `v1.0.140`, released 19 January 2026
{: #fleets-worker-boms-v1_0_140}

The following table shows the components included in the {{site.data.keyword.codeengineshort}} fleet worker image v1.0.140.
{: shortdesc}

| Component | Version | Description |
| ---- | ---- | ---- |
|UBUNTU_24_04| Kernel: 6.8.0-1042<br/>podman: 4.9.3<br/>s3fs: 1.93|Resolves the following CVEs: <br/>[CVE-2016-9843](https://nvd.nist.gov/vuln/detail/cve-2016-9843){: external}, [CVE-2025-13151](https://nvd.nist.gov/vuln/detail/cve-2025-13151){: external}, [CVE-2025-13836](https://nvd.nist.gov/vuln/detail/cve-2025-13836){: external}, [CVE-2025-66293](https://nvd.nist.gov/vuln/detail/cve-2025-66293){: external}, [CVE-2026-21441](https://nvd.nist.gov/vuln/detail/cve-2026-21441){: external}, [CVE-2026-22695](https://nvd.nist.gov/vuln/detail/cve-2026-22695){: external}, [CVE-2026-22801](https://nvd.nist.gov/vuln/detail/cve-2026-22801){: external}|
| Nvidia CUDA | Driver: 580.126.09<br/> Toolkit: 12.6.3<br/> NVIDIA Fabric Manager: 580.126.09 | |
{: caption="Worker image v1.0.140" caption-side="bottom"}
{: #fleets-worker-boms-v1_0_140-component-table}


### Worker image `v1.0.132`, released 12 January 2026
{: #fleets-worker-boms-v1_0_132}

The following table shows the components included in the {{site.data.keyword.codeengineshort}} fleet worker image v1.0.132.
{: shortdesc}

| Component | Version | Description |
| ---- | ---- | ---- |
|UBUNTU_24_04| Kernel: 6.8.0-1042<br/>podman: 4.9.3<br/>s3fs: 1.93|Resolves the following CVEs: <br/>[CVE-2025-13601](https://nvd.nist.gov/vuln/detail/cve-2025-13601){: external}, [CVE-2025-14087](https://nvd.nist.gov/vuln/detail/cve-2025-14087){: external}, [CVE-2025-3360](https://nvd.nist.gov/vuln/detail/cve-2025-3360){: external}, [CVE-2025-6052](https://nvd.nist.gov/vuln/detail/cve-2025-6052){: external}, [CVE-2025-64505](https://nvd.nist.gov/vuln/detail/cve-2025-64505){: external}, [CVE-2025-64506](https://nvd.nist.gov/vuln/detail/cve-2025-64506){: external}, [CVE-2025-64720](https://nvd.nist.gov/vuln/detail/cve-2025-64720){: external}, [CVE-2025-65018](https://nvd.nist.gov/vuln/detail/cve-2025-65018){: external}, [CVE-2025-66418](https://nvd.nist.gov/vuln/detail/cve-2025-66418){: external}, [CVE-2025-66471](https://nvd.nist.gov/vuln/detail/cve-2025-66471){: external}, [CVE-2025-68973](https://nvd.nist.gov/vuln/detail/cve-2025-68973){: external}, [CVE-2025-69277](https://nvd.nist.gov/vuln/detail/cve-2025-69277){: external}, [CVE-2025-6966](https://nvd.nist.gov/vuln/detail/cve-2025-6966){: external}, [CVE-2025-7039](https://nvd.nist.gov/vuln/detail/cve-2025-7039){: external}, [CVE-2025-7424](https://nvd.nist.gov/vuln/detail/cve-2025-7424){: external}|
| Nvidia CUDA | Driver: 580.105.08<br/> Toolkit: 12.6.3<br/> NVIDIA Fabric Manager: 580.105.08 | |
{: caption="Worker image v1.0.132" caption-side="bottom"}
{: #fleets-worker-boms-v1_0_132-component-table}


### Worker image `v1.0.94`, released 10 December 2025
{: #fleets-worker-boms-v1_0_94}

The following table shows the components included in the {{site.data.keyword.codeengineshort}} fleet worker image v1.0.94.
{: shortdesc}

| Component | Version | Description |
| ---- | ---- | ---- |
|UBUNTU_24_04| Kernel: 6.8.0-1041<br/>podman: 4.9.3<br/>s3fs: 1.93|Resolves the following CVEs: <br/>N/A|
| Nvidia CUDA | Driver: 580.105.08<br/> Toolkit: 12.6.3<br/> NVIDIA Fabric Manager: 580.105.08 | |
{: caption="Worker image v1.0.94" caption-side="bottom"}
{: #fleets-worker-boms-v1_0_94-component-table}


### Worker image `v1.0.88`, released 01 December 2025
{: #fleets-worker-boms-v1_0_88}

The following table shows the components included in the {{site.data.keyword.codeengineshort}} fleet worker image v1.0.88.
{: shortdesc}

| Component | Version | Description |
| ---- | ---- | ---- |
|UBUNTU_24_04| Kernel: 6.8.0-1041<br/>podman: 4.9.3<br/>s3fs: 1.93|Resolves the following CVEs: <br/>[CVE-2025-6075](https://nvd.nist.gov/vuln/detail/cve-2025-6075){: external}, [CVE-2025-8291](https://nvd.nist.gov/vuln/detail/cve-2025-8291){: external}|
| Nvidia CUDA | Driver: 580.105.08<br/> Toolkit: 12.6.3<br/> NVIDIA Fabric Manager: 580.105.08 | |
{: caption="Worker image v1.0.88" caption-side="bottom"}
{: #fleets-worker-boms-v1_0_88-component-table}


### Worker image `v1.0.73`, released 17 November 2025
{: #fleets-worker-boms-v1_0_73}

The following table shows the components included in the {{site.data.keyword.codeengineshort}} fleet worker image v1.0.73.
{: shortdesc}

| Component | Version | Description |
| ---- | ---- | ---- |
|UBUNTU_24_04| Kernel: 6.8.0-1040<br/>podman: 4.9.3<br/>s3fs: 1.93|Resolves the following CVEs: <br/>N/A|
| Nvidia CUDA | Driver: 580.105.08<br/> Toolkit: 12.6.3<br/> NVIDIA Fabric Manager: 580.105.08 | |
{: caption="Worker image v1.0.73" caption-side="bottom"}
{: #fleets-worker-boms-v1_0_73-component-table}


### Worker image `v1.0.66`, released 10 November 2025
{: #fleets-worker-boms-v1_0_66}

The following table shows the components included in the {{site.data.keyword.codeengineshort}} fleet worker image v1.0.66.
{: shortdesc}

| Component | Version | Description |
| ---- | ---- | ---- |
|UBUNTU_24_04| Kernel: 6.8.0-1040<br/>podman: 4.9.3<br/>s3fs: 1.93|Resolves the following CVEs: <br/>[CVE-2025-7425](https://nvd.nist.gov/vuln/detail/cve-2025-7425){: external}, [CVE-2025-8114](https://nvd.nist.gov/vuln/detail/cve-2025-8114){: external}|
| Nvidia CUDA | Driver: 580.105.08<br/> Toolkit: 12.6.3<br/> NVIDIA Fabric Manager: 580.105.08 | |
{: caption="Worker image v1.0.66" caption-side="bottom"}
{: #fleets-worker-boms-v1_0_66-component-table}


### Worker image `v1.0.55`, released 03 November 2025
{: #fleets-worker-boms-v1_0_55}

The following table shows the components included in the {{site.data.keyword.codeengineshort}} fleet worker image v1.0.55.
{: shortdesc}

| Component | Version | Description |
| ---- | ---- | ---- |
|UBUNTU_24_04| Kernel: 6.8.0-1040<br/>podman: 4.9.3<br/>s3fs: 1.93|Resolves the following CVEs: <br/>N/A|
| Nvidia CUDA | Driver: 580.95.05<br/> Toolkit: 12.6.3<br/> NVIDIA Fabric Manager: 580.95.05 | |
{: caption="Worker image v1.0.55" caption-side="bottom"}
{: #fleets-worker-boms-v1_0_55-component-table}


### Worker image `v1.0.49`, released 26 October 2025
{: #fleets-worker-boms-v1_0_49}

The following table shows the components included in the {{site.data.keyword.codeengineshort}} fleet worker image v1.0.49.
{: shortdesc}

| Component | Version | Description |
| ---- | ---- | ---- |
|UBUNTU_24_04| Kernel: 6.8.0-1039<br/>podman: 4.9.3<br/>s3fs: 1.93|Resolves the following CVEs: <br/>[CVE-2025-40778](https://nvd.nist.gov/vuln/detail/cve-2025-40778){: external}, [CVE-2025-40780](https://nvd.nist.gov/vuln/detail/cve-2025-40780){: external}, [CVE-2025-8677](https://nvd.nist.gov/vuln/detail/cve-2025-8677){: external}|
| Nvidia CUDA | Driver: 580.95.05<br/> Toolkit: 12.6.3<br/> NVIDIA Fabric Manager: 580.95.05 | |
{: caption="Worker image v1.0.49" caption-side="bottom"}
{: #fleets-worker-boms-v1_0_49-component-table}


### Worker image `v1.0.42`, released 20 October 2025
{: #fleets-worker-boms-v1_0_42}

The following table shows the components included in the {{site.data.keyword.codeengineshort}} fleet worker image v1.0.42.
{: shortdesc}

| Component | Version | Description |
| ---- | ---- | ---- |
|UBUNTU_24_04| Kernel: 6.8.0-1038<br/>podman: 4.9.3<br/>s3fs: 1.93|Resolves the following CVEs: <br/>[CVE-2024-10963](https://nvd.nist.gov/vuln/detail/cve-2024-10963){: external}, [CVE-2025-41244](https://nvd.nist.gov/vuln/detail/cve-2025-41244){: external}, [CVE-2025-9230](https://nvd.nist.gov/vuln/detail/cve-2025-9230){: external}|
| Nvidia CUDA | Driver: 580.95.05<br/> Toolkit: 12.6.3<br/> NVIDIA Fabric Manager: 580.95.05 | |
{: caption="Worker image v1.0.42" caption-side="bottom"}
{: #fleets-worker-boms-v1_0_42-component-table}


### Worker image `v1.0.15`, released 26 September 2025
{: #fleets-worker-boms-v1_0_15}

The following table shows the components included in the {{site.data.keyword.codeengineshort}} fleet worker image v1.0.15.
{: shortdesc}

| Component | Version | Description |
| ---- | ---- | ---- |
|UBUNTU_24_04| Kernel: 6.8.0-1036<br/>podman: 4.9.3<br/>s3fs: 1.93|Resolves the following CVEs: <br/>[CVE-2022-49043](https://nvd.nist.gov/vuln/detail/cve-2022-49043){: external}, [CVE-2022-4968](https://nvd.nist.gov/vuln/detail/cve-2022-4968){: external}, [CVE-2023-27043](https://nvd.nist.gov/vuln/detail/cve-2023-27043){: external}, [CVE-2024-10224](https://nvd.nist.gov/vuln/detail/cve-2024-10224){: external}, [CVE-2024-11003](https://nvd.nist.gov/vuln/detail/cve-2024-11003){: external}, [CVE-2024-11053](https://nvd.nist.gov/vuln/detail/cve-2024-11053){: external}, [CVE-2024-11187](https://nvd.nist.gov/vuln/detail/cve-2024-11187){: external}, [CVE-2024-11584](https://nvd.nist.gov/vuln/detail/cve-2024-11584){: external}, [CVE-2024-12084](https://nvd.nist.gov/vuln/detail/cve-2024-12084){: external}, [CVE-2024-12085](https://nvd.nist.gov/vuln/detail/cve-2024-12085){: external}, [CVE-2024-12086](https://nvd.nist.gov/vuln/detail/cve-2024-12086){: external}, [CVE-2024-12087](https://nvd.nist.gov/vuln/detail/cve-2024-12087){: external}, [CVE-2024-12088](https://nvd.nist.gov/vuln/detail/cve-2024-12088){: external}, [CVE-2024-12133](https://nvd.nist.gov/vuln/detail/cve-2024-12133){: external}, [CVE-2024-12243](https://nvd.nist.gov/vuln/detail/cve-2024-12243){: external}, [CVE-2024-12254](https://nvd.nist.gov/vuln/detail/cve-2024-12254){: external}, [CVE-2024-12705](https://nvd.nist.gov/vuln/detail/cve-2024-12705){: external}, [CVE-2024-12718](https://nvd.nist.gov/vuln/detail/cve-2024-12718){: external}, [CVE-2024-12747](https://nvd.nist.gov/vuln/detail/cve-2024-12747){: external}, [CVE-2024-13176](https://nvd.nist.gov/vuln/detail/cve-2024-13176){: external}, [CVE-2024-20696](https://nvd.nist.gov/vuln/detail/cve-2024-20696){: external}, [CVE-2024-23337](https://nvd.nist.gov/vuln/detail/cve-2024-23337){: external}, [CVE-2024-25260](https://nvd.nist.gov/vuln/detail/cve-2024-25260){: external}, [CVE-2024-26458](https://nvd.nist.gov/vuln/detail/cve-2024-26458){: external}, [CVE-2024-26461](https://nvd.nist.gov/vuln/detail/cve-2024-26461){: external}, [CVE-2024-26462](https://nvd.nist.gov/vuln/detail/cve-2024-26462){: external}, [CVE-2024-34459](https://nvd.nist.gov/vuln/detail/cve-2024-34459){: external}, [CVE-2024-3596](https://nvd.nist.gov/vuln/detail/cve-2024-3596){: external}, [CVE-2024-37891](https://nvd.nist.gov/vuln/detail/cve-2024-37891){: external}, [CVE-2024-43802](https://nvd.nist.gov/vuln/detail/cve-2024-43802){: external}, [CVE-2024-45490](https://nvd.nist.gov/vuln/detail/cve-2024-45490){: external}, [CVE-2024-45491](https://nvd.nist.gov/vuln/detail/cve-2024-45491){: external}, [CVE-2024-45492](https://nvd.nist.gov/vuln/detail/cve-2024-45492){: external}, [CVE-2024-45774](https://nvd.nist.gov/vuln/detail/cve-2024-45774){: external}, [CVE-2024-45775](https://nvd.nist.gov/vuln/detail/cve-2024-45775){: external}, [CVE-2024-45776](https://nvd.nist.gov/vuln/detail/cve-2024-45776){: external}, [CVE-2024-45777](https://nvd.nist.gov/vuln/detail/cve-2024-45777){: external}, [CVE-2024-45778](https://nvd.nist.gov/vuln/detail/cve-2024-45778){: external}, [CVE-2024-45779](https://nvd.nist.gov/vuln/detail/cve-2024-45779){: external}, [CVE-2024-45780](https://nvd.nist.gov/vuln/detail/cve-2024-45780){: external}, [CVE-2024-45781](https://nvd.nist.gov/vuln/detail/cve-2024-45781){: external}, [CVE-2024-45782](https://nvd.nist.gov/vuln/detail/cve-2024-45782){: external}, [CVE-2024-45783](https://nvd.nist.gov/vuln/detail/cve-2024-45783){: external}, [CVE-2024-47081](https://nvd.nist.gov/vuln/detail/cve-2024-47081){: external}, [CVE-2024-47606](https://nvd.nist.gov/vuln/detail/cve-2024-47606){: external}, [CVE-2024-47814](https://nvd.nist.gov/vuln/detail/cve-2024-47814){: external}, [CVE-2024-48957](https://nvd.nist.gov/vuln/detail/cve-2024-48957){: external}, [CVE-2024-48958](https://nvd.nist.gov/vuln/detail/cve-2024-48958){: external}, [CVE-2024-48990](https://nvd.nist.gov/vuln/detail/cve-2024-48990){: external}, [CVE-2024-48991](https://nvd.nist.gov/vuln/detail/cve-2024-48991){: external}, [CVE-2024-48992](https://nvd.nist.gov/vuln/detail/cve-2024-48992){: external}, [CVE-2024-50349](https://nvd.nist.gov/vuln/detail/cve-2024-50349){: external}, [CVE-2024-50602](https://nvd.nist.gov/vuln/detail/cve-2024-50602){: external}, [CVE-2024-52006](https://nvd.nist.gov/vuln/detail/cve-2024-52006){: external}, [CVE-2024-52533](https://nvd.nist.gov/vuln/detail/cve-2024-52533){: external}, [CVE-2024-53427](https://nvd.nist.gov/vuln/detail/cve-2024-53427){: external}, [CVE-2024-55549](https://nvd.nist.gov/vuln/detail/cve-2024-55549){: external}, [CVE-2024-56171](https://nvd.nist.gov/vuln/detail/cve-2024-56171){: external}, [CVE-2024-56201](https://nvd.nist.gov/vuln/detail/cve-2024-56201){: external}, [CVE-2024-56326](https://nvd.nist.gov/vuln/detail/cve-2024-56326){: external}, [CVE-2024-56406](https://nvd.nist.gov/vuln/detail/cve-2024-56406){: external}, [CVE-2024-5742](https://nvd.nist.gov/vuln/detail/cve-2024-5742){: external}, [CVE-2024-6174](https://nvd.nist.gov/vuln/detail/cve-2024-6174){: external}, [CVE-2024-6232](https://nvd.nist.gov/vuln/detail/cve-2024-6232){: external}, [CVE-2024-6345](https://nvd.nist.gov/vuln/detail/cve-2024-6345){: external}, [CVE-2024-6923](https://nvd.nist.gov/vuln/detail/cve-2024-6923){: external}, [CVE-2024-7592](https://nvd.nist.gov/vuln/detail/cve-2024-7592){: external}, [CVE-2024-8088](https://nvd.nist.gov/vuln/detail/cve-2024-8088){: external}, [CVE-2024-8096](https://nvd.nist.gov/vuln/detail/cve-2024-8096){: external}, [CVE-2024-8176](https://nvd.nist.gov/vuln/detail/cve-2024-8176){: external}, [CVE-2024-9143](https://nvd.nist.gov/vuln/detail/cve-2024-9143){: external}, [CVE-2024-9287](https://nvd.nist.gov/vuln/detail/cve-2024-9287){: external}, [CVE-2024-9681](https://nvd.nist.gov/vuln/detail/cve-2024-9681){: external}, [CVE-2025-0622](https://nvd.nist.gov/vuln/detail/cve-2025-0622){: external}, [CVE-2025-0624](https://nvd.nist.gov/vuln/detail/cve-2025-0624){: external}, [CVE-2025-0677](https://nvd.nist.gov/vuln/detail/cve-2025-0677){: external}, [CVE-2025-0678](https://nvd.nist.gov/vuln/detail/cve-2025-0678){: external}, [CVE-2025-0684](https://nvd.nist.gov/vuln/detail/cve-2025-0684){: external}, [CVE-2025-0685](https://nvd.nist.gov/vuln/detail/cve-2025-0685){: external}, [CVE-2025-0686](https://nvd.nist.gov/vuln/detail/cve-2025-0686){: external}, [CVE-2025-0689](https://nvd.nist.gov/vuln/detail/cve-2025-0689){: external}, [CVE-2025-0690](https://nvd.nist.gov/vuln/detail/cve-2025-0690){: external}, [CVE-2025-0938](https://nvd.nist.gov/vuln/detail/cve-2025-0938){: external}, [CVE-2025-1118](https://nvd.nist.gov/vuln/detail/cve-2025-1118){: external}, [CVE-2025-1125](https://nvd.nist.gov/vuln/detail/cve-2025-1125){: external}, [CVE-2025-1215](https://nvd.nist.gov/vuln/detail/cve-2025-1215){: external}, [CVE-2025-1365](https://nvd.nist.gov/vuln/detail/cve-2025-1365){: external}, [CVE-2025-1371](https://nvd.nist.gov/vuln/detail/cve-2025-1371){: external}, [CVE-2025-1372](https://nvd.nist.gov/vuln/detail/cve-2025-1372){: external}, [CVE-2025-1377](https://nvd.nist.gov/vuln/detail/cve-2025-1377){: external}, [CVE-2025-1390](https://nvd.nist.gov/vuln/detail/cve-2025-1390){: external}, [CVE-2025-1632](https://nvd.nist.gov/vuln/detail/cve-2025-1632){: external}, [CVE-2025-1795](https://nvd.nist.gov/vuln/detail/cve-2025-1795){: external}, [CVE-2025-22134](https://nvd.nist.gov/vuln/detail/cve-2025-22134){: external}, [CVE-2025-22247](https://nvd.nist.gov/vuln/detail/cve-2025-22247){: external}, [CVE-2025-24014](https://nvd.nist.gov/vuln/detail/cve-2025-24014){: external}, [CVE-2025-24528](https://nvd.nist.gov/vuln/detail/cve-2025-24528){: external}, [CVE-2025-24855](https://nvd.nist.gov/vuln/detail/cve-2025-24855){: external}, [CVE-2025-24928](https://nvd.nist.gov/vuln/detail/cve-2025-24928){: external}, [CVE-2025-25724](https://nvd.nist.gov/vuln/detail/cve-2025-25724){: external}, [CVE-2025-26465](https://nvd.nist.gov/vuln/detail/cve-2025-26465){: external}, [CVE-2025-26466](https://nvd.nist.gov/vuln/detail/cve-2025-26466){: external}, [CVE-2025-26603](https://nvd.nist.gov/vuln/detail/cve-2025-26603){: external}, [CVE-2025-27113](https://nvd.nist.gov/vuln/detail/cve-2025-27113){: external}, [CVE-2025-27516](https://nvd.nist.gov/vuln/detail/cve-2025-27516){: external}, [CVE-2025-27613](https://nvd.nist.gov/vuln/detail/cve-2025-27613){: external}, [CVE-2025-27614](https://nvd.nist.gov/vuln/detail/cve-2025-27614){: external}, [CVE-2025-29087](https://nvd.nist.gov/vuln/detail/cve-2025-29087){: external}, [CVE-2025-29088](https://nvd.nist.gov/vuln/detail/cve-2025-29088){: external}, [CVE-2025-30258](https://nvd.nist.gov/vuln/detail/cve-2025-30258){: external}, [CVE-2025-31115](https://nvd.nist.gov/vuln/detail/cve-2025-31115){: external}, [CVE-2025-32414](https://nvd.nist.gov/vuln/detail/cve-2025-32414){: external}, [CVE-2025-32415](https://nvd.nist.gov/vuln/detail/cve-2025-32415){: external}, [CVE-2025-32462](https://nvd.nist.gov/vuln/detail/cve-2025-32462){: external}, [CVE-2025-32463](https://nvd.nist.gov/vuln/detail/cve-2025-32463){: external}, [CVE-2025-32728](https://nvd.nist.gov/vuln/detail/cve-2025-32728){: external}, [CVE-2025-3277](https://nvd.nist.gov/vuln/detail/cve-2025-3277){: external}, [CVE-2025-32988](https://nvd.nist.gov/vuln/detail/cve-2025-32988){: external}, [CVE-2025-32989](https://nvd.nist.gov/vuln/detail/cve-2025-32989){: external}, [CVE-2025-32990](https://nvd.nist.gov/vuln/detail/cve-2025-32990){: external}, [CVE-2025-3576](https://nvd.nist.gov/vuln/detail/cve-2025-3576){: external}, [CVE-2025-40909](https://nvd.nist.gov/vuln/detail/cve-2025-40909){: external}, [CVE-2025-4138](https://nvd.nist.gov/vuln/detail/cve-2025-4138){: external}, [CVE-2025-4330](https://nvd.nist.gov/vuln/detail/cve-2025-4330){: external}, [CVE-2025-4373](https://nvd.nist.gov/vuln/detail/cve-2025-4373){: external}, [CVE-2025-4435](https://nvd.nist.gov/vuln/detail/cve-2025-4435){: external}, [CVE-2025-4516](https://nvd.nist.gov/vuln/detail/cve-2025-4516){: external}, [CVE-2025-4517](https://nvd.nist.gov/vuln/detail/cve-2025-4517){: external}, [CVE-2025-4598](https://nvd.nist.gov/vuln/detail/cve-2025-4598){: external}, [CVE-2025-46835](https://nvd.nist.gov/vuln/detail/cve-2025-46835){: external}, [CVE-2025-47268](https://nvd.nist.gov/vuln/detail/cve-2025-47268){: external}, [CVE-2025-47273](https://nvd.nist.gov/vuln/detail/cve-2025-47273){: external}, [CVE-2025-48060](https://nvd.nist.gov/vuln/detail/cve-2025-48060){: external}, [CVE-2025-48384](https://nvd.nist.gov/vuln/detail/cve-2025-48384){: external}, [CVE-2025-48385](https://nvd.nist.gov/vuln/detail/cve-2025-48385){: external}, [CVE-2025-48386](https://nvd.nist.gov/vuln/detail/cve-2025-48386){: external}, [CVE-2025-4877](https://nvd.nist.gov/vuln/detail/cve-2025-4877){: external}, [CVE-2025-4878](https://nvd.nist.gov/vuln/detail/cve-2025-4878){: external}, [CVE-2025-48964](https://nvd.nist.gov/vuln/detail/cve-2025-48964){: external}, [CVE-2025-49794](https://nvd.nist.gov/vuln/detail/cve-2025-49794){: external}, [CVE-2025-49796](https://nvd.nist.gov/vuln/detail/cve-2025-49796){: external}, [CVE-2025-50181](https://nvd.nist.gov/vuln/detail/cve-2025-50181){: external}, [CVE-2025-5054](https://nvd.nist.gov/vuln/detail/cve-2025-5054){: external}, [CVE-2025-5318](https://nvd.nist.gov/vuln/detail/cve-2025-5318){: external}, [CVE-2025-5351](https://nvd.nist.gov/vuln/detail/cve-2025-5351){: external}, [CVE-2025-5372](https://nvd.nist.gov/vuln/detail/cve-2025-5372){: external}, [CVE-2025-53905](https://nvd.nist.gov/vuln/detail/cve-2025-53905){: external}, [CVE-2025-53906](https://nvd.nist.gov/vuln/detail/cve-2025-53906){: external}, [CVE-2025-5467](https://nvd.nist.gov/vuln/detail/cve-2025-5467){: external}, [CVE-2025-5914](https://nvd.nist.gov/vuln/detail/cve-2025-5914){: external}, [CVE-2025-5915](https://nvd.nist.gov/vuln/detail/cve-2025-5915){: external}, [CVE-2025-5916](https://nvd.nist.gov/vuln/detail/cve-2025-5916){: external}, [CVE-2025-5917](https://nvd.nist.gov/vuln/detail/cve-2025-5917){: external}, [CVE-2025-5987](https://nvd.nist.gov/vuln/detail/cve-2025-5987){: external}, [CVE-2025-6019](https://nvd.nist.gov/vuln/detail/cve-2025-6019){: external}, [CVE-2025-6020](https://nvd.nist.gov/vuln/detail/cve-2025-6020){: external}, [CVE-2025-6021](https://nvd.nist.gov/vuln/detail/cve-2025-6021){: external}, [CVE-2025-6069](https://nvd.nist.gov/vuln/detail/cve-2025-6069){: external}, [CVE-2025-6170](https://nvd.nist.gov/vuln/detail/cve-2025-6170){: external}, [CVE-2025-6395](https://nvd.nist.gov/vuln/detail/cve-2025-6395){: external}, [CVE-2025-6965](https://nvd.nist.gov/vuln/detail/cve-2025-6965){: external}, [CVE-2025-7709](https://nvd.nist.gov/vuln/detail/cve-2025-7709){: external}, [CVE-2025-8067](https://nvd.nist.gov/vuln/detail/cve-2025-8067){: external}, [CVE-2025-8194](https://nvd.nist.gov/vuln/detail/cve-2025-8194){: external}, [CVE-2025-9714](https://nvd.nist.gov/vuln/detail/cve-2025-9714){: external}|
| Nvidia CUDA | Driver: 580.82.07<br/> Toolkit: 12.6.3 | |
{: caption="Worker image v1.0.15" caption-side="bottom"}
{: #fleets-worker-boms-v1_0_15-component-table}



<!-- Sample formatting of a proper changelog entry below - keep for reference - do not remove
### Worker image `v1.0.56`, released 30 September 2025
{: #fleets-worker-boms-v1_0_56}

The following table shows the components included in the {[kn-service]} fleet worker image `v1.0.56`.
{: shortdesc}

| Component | Version | Description |
| ---- | ---- | ---- |
|UBUNTU_24_04| Kernel: 6.8.0-1033<br/>podman: 4.9.3<br/>s3fs: 1.93|Resolves the following CVEs: [CVE-2024-11584](https://nvd.nist.gov/vuln/detail/cve-2024-11584){: external}, [CVE-2024-6174](https://nvd.nist.gov/vuln/detail/cve-2024-6174){: external}, [CVE-2025-37797](https://nvd.nist.gov/vuln/detail/cve-2025-37797){: external}, [CVE-2025-38083](https://nvd.nist.gov/vuln/detail/cve-2025-38083){: external}, [CVE-2025-40909](https://nvd.nist.gov/vuln/detail/cve-2025-40909){: external}, and [CVE-2025-6965](https://nvd.nist.gov/vuln/detail/cve-2025-6965){: external}.|
| Nvidia CUDA | Driver: 580.65.06<br/> Toolkit: 12.6.3 | |
{: caption="Worker image v1.0.56" caption-side="bottom"}
{: #fleets-worker-boms-v1_0_56-component-table}
-->
