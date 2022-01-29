Welcome to the Enarx-Demo wiki!   - (Brief intro to enarx with a simple demo, hope you enjoy it :smile:)

<p>
  <img alt="Light" src="images/enarx-black-400-bg.png">
&nbsp; &nbsp; &nbsp; &nbsp;
  <img alt="Dark" src="images/ml.jpg">
</p>


1. <a href="#what">What Is Enarx?</a>
1. <a href="#purpose">What Is Enarx For?</a>
1. <a href="#problem">What Problem Does Enarx Solve?</a>
1. <a href="#principles">What Design Principles Underlie Enarx?</a>
1. <a href="#how">How Does Enarx Accomplish Its Goals?</a>


<a name="what" />

## What Is Enarx?

Enarx is a framework for deploying or running TEE's instances without the need to rewrite application or implement attestation diffrently. You might wonder what are TEE's, TEE stands for "Trusted Execution Enviroment", it is a secure area in the main processor and guranteed that data and and code loaded into it are protected with respect to confidetiality and integrity, for more info check [the enarx official website](https://enarx.dev/)

<a name="purpose" />

## What Is Enarx For?

To understand Enarx purpose you first have to understand what confidential computing is, it is simply the protection of data in use by performing computation in hardware based Trusted Execution Enviroments (TEE), so enarx is one of the projects under confidential computing that aim to simplify the deployment of your workload into the TEE from various silicon vendors. To learn more about Confidential Computing and TEE's check out the [official website](https://confidentialcomputing.io/) or vist my blog post on [C3](https://jnyfah.github.io/blog-post2.html) and [TEE's](https://jnyfah.github.io/blog-post3.html)

<a name="problem" />

## What Problem Does Enarx Solve?
When you run workload on a system on the cloud or on local device, there are lots and lots of layers with probably diffrent owners as shown in the figure below, from hardware vendors to Cloud Service Providers  to middleware vendors to Operating System vendors to application vendors to you, the workload owner. This means you need to trust every single layer, and the owner of every single layer, not only to do what they say they will do, but also not to be compromised.  This is a big stretch when it comes to running sensitive workloads. So here is where Enarx comes in. Enarx is a project which is trying to address this problem of having to trust all of 
those layers with the help of Trusted Execution Enviroments, you can read more on [Mike Bursell's articles](https://aliceevebob.com/2019/05/07/announcing-enarx/).
<p>
  <img alt="Light" src="images/images/cloud-container-arch.png">
&nbsp; &nbsp; &nbsp; &nbsp;
  <img alt="Dark" src="images/images/reduced-arch.png">
</p>

Running an application in TEE's is not that simple as there are diffrent silicon vendors with diffrent TEE's that means you need to develop you application specific to that platform, which means no portability. Enarx to the rescue! enarx also solves this problem by letting you set you compiled target to web assembly (a portable compilation target for running applications in the browser) we use WASI, a we assembly system interface that allows we assembly outside oth the browser, check out demos created by outreachy applicants on how to compile diffrent programming languages to WASI [here](https://github.com/enarx/outreachy)

<a name="how" />

## How Does Enarx Accomplish Its Goals?
Enarx accomplishes its goals with the help of TEE's and web assembly as earlier stated. Read more on [Mike Brusell's Blog Post](https://aliceevebob.com/2020/04/28/an-enarx-milestone-binaries/)

[[images/images/enarx-general-arch.webp]]