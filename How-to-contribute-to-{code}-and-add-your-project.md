## What are we looking for in {code} projects? ##

The {code} team is looking for projects that maximize the presence in the open-source world while solving problems. Projects that include elements that can be contributed to relevant non-Dell EMC open source technologies AND solve customer problems are a big plus, but individually both are important.

---
## The three tenants of effective Open Source ##

{code} will be cautious of things that obscure value to the open-source community. These can include large scope endeavors that are poorly documented and contain redundant or rewrites of existing open-source code.

Projects are guided and ultimately selected if they adhere to three key principals:

### Acting in the best interest of the community ###

If a project is going to be accepted positively by the community it must solve an actual problem. While this may seem obvious, its important to consider situations where projects are pushed to be open sourced for the wrong reasons.

### Transparency ###

Projects must be fully transparent in their intentions and directions. For example, we do not support projects that do not operate in the open. There should be no hidden internal code repositories, bug tracking systems, or private roadmaps. All of these sorts of processes should be done in the open, and we believe leveraging GitHub for these tasks forms a good model for effectively communicating to the community.

### Consume-ability ###

The projects must be shared and published in a way that makes then usable by a broad set of people. For example, if you publish source code, but fail to also publish documentation and a process to compile and execute that code, its not broadly consumable. Projects should have everything needed to effectively consume value from it, including documentation, compilation, and configuration information.

## The Process ##
Before starting the process, it’s best to engage the {code} team about 
the project, by sending an email to [code@dell.com](mailto:code@dell.com). This email should include the following information:
* Name and Contact Information
* Description and Overview of the Project
* Have you reviewed the [DevHigh5 checklist](https://github.com/codedellemc/codedellemc.github.io/wiki/DevHigh5-Program-Overview-and-FAQ)?
* Links to existing repos or other documents
* Details on any Dell EMC products that might be involved in the project

All contributors shall follow the Contributor Agreement guidelines [provided here](https://github.com/codedellemc/codedellemc.github.io/wiki/Contributor-Agreement).

Also see [Governance and Contributions](https://github.com/codedellemc/codedellemc.github.io/wiki/%7Bcode%7D-Governance,-Contributing,-and-Code-of-Conduct)

### Stage 1 – Open Development
We encourage open development and collaboration using Github.com and personal repositories. The use of Github repos helps emphasize good coding, establishing the baseline for how to maintain published code moving forward, and ensure the contents of a project are not sensitive ahead of time.

Prior to submitting a request to {code}, the project should be published to GitHub via a personal account/repo.

### Stage 2 – Documentation & licensing
It is important to ensure a repo has proper documentation to describe the work and make it as useful as possible. There is an expectation that the instructions to get the code up and running are simple, concise, and accurate. If relevant there should also be documentation that helps someone take advantage of the code outside of prescribed situations included as examples.

Is the documentation in Markdown format?  Is it organized in a meaningful way? Is there a problem statement, expectations of code usage, requirements, dependencies, install instructions, and examples in place? Is there recognition/first contributors, references to other code, licensing and support statements in place?

Please use [Sample README.md](https://github.com/codedellemc/codedellemc.github.io/wiki/Sample-README.md) as a skeleton for your project.

All contributions should be licensed under the MIT license.  Lieu of the MIT license, you may use the BSD 2 or 3 clause license as [outlined here](https://github.com/codedellemc/codedellemc.github.io/wiki/%7Bcode%7D-License-Information)
 
Projects linked to by {code} by Dell EMC should license their project code under a license that is recognized by the Open Source Initiative as compliant with the Open Source definition. 

### Step 3 – Open Testing
It will be important to ensure that the code has been tested against many situations and limitations are well known before it is published to {code}. Having the code successfully used already is a big plus in terms of ensuring this step is satisfied.  If code is continually being updated during a testing period, ensure branching is being used or the latest commit is the desired test candidate.

How many people have tested the code? Is it being used on a continuous basis? Have you received any feedback from the users? How long as the code been published? Does the code pose any risks to a customer?

### Step 4 – Verify {code} Requirements
Code that is hosted or linked to/from the {code} site may be viewed by some and materialize as supported in some ways. It is important that there is a support statement that speaks to a community driven process and lack of formal (Dell Technologies) service level agreements (SLAs). Although there are no SLAs, the community does expect involvement from code authors so you must be willing to answer questions about your code.

### Step 5 – Publish to {code}
The last step is to get the code published to the {code} GitHub site. There are three options in this stage.

1. For projects that will be controlled by the {code} team, the existing repo should be cloned and re-initialized.
2. If the submitter will maintain the project, the {code} GitHub account will maintain a fork and update the fork upon request.
3. Otherwise, a simple link may be used to recognize other GitHub repos where the author maintains all aspects of the releases.