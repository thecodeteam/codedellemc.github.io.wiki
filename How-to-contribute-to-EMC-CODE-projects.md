## What are we looking for in EMC CODE projects?
------------------------------------------------
The EMC CODE(tm) team is looking for projects that maximize the EMC 
Federation’s presence in the open-source world while solving problems 
with EMC and non-EMC technology. Projects that include elements that 
can be contributed to relevant non-EMC open source technologies AND 
solve EMC customer problems are a big plus, but individually both are
important. Scripts that are small and concise that solve customer problems 
are also a big plus. **We are looking for innovative approaches to solving problems!**

EMC CODE will be cautious of things that obscure value to the open-source 
community. These can include large scope endeavors that are poorly 
documented and contain redundant or rewrites of existing open-source 
code.

EMC CODE believes in the mantra of **“CODE OPEN, DEPLOY EVERYWHERE”**. 
If it’s not on Github, it doesn’t exist. Certain minimalistic formatting is also
required. 

Before starting the process, it’s best to engage the EMC CODE team about 
the project, by sending an email to [emccode@emc.com](mailto:emccode@emc.com). This email should include the following information:
* Name and Contact Information
* Description and Overview of the Project
* Have you reviewed the [DevHigh5 checklist](https://github.com/emccode/emccode.github.io/wiki/DevHigh5-Program-Overview-and-FAQ)?
* Links to existing repos or other documents
* Details on any EMC products that might be involved in the project
* Planned Licensing Model 

Contributor will provide a license file or place into a header language that identifies the license and the fact the contribution is being provided under the DCO ("Developer Certificate of Origin" http://elinux.org/Developer_Certificate_Of_Origin). 

Also see [Governance and Contributions](https://github.com/emccode/emccode.github.io/wiki/EMC-CODE-Governance-and-Contributing-Guidelines)

### Stage 1 – Open Development
We encourage open development and collaboration using Github.com and 
personal repositories. The use of Github repos helps emphasize good 
coding, establishing the baseline for how to maintain published code 
moving forward, and ensure the contents of a project are not sensitive ahead of time.

Prior to submitting a request to EMC CODE, the project should be published 
to Github via a personal account/repo.

### Stage 2 – Documentation & licensing
It is important to ensure a repo has proper documentation to describe the 
work and make it as useful as possible. There is an expectation that the 
instructions to get the code up and running are simple, concise, and 
accurate. If relevant there should also be documentation that helps 
someone take advantage of the code outside of prescribed situations 
included as examples.

Is the documentation in Markdown format?  Is it organized in a meaningful 
way? Is there a problem statement, expectations of code usage, 
requirements, dependencies, install instructions, and examples in place? Is 
there recognition/first contributors, references to other code, licensing and 
support statements in place?

Please use [Sample README.md](https://github.com/emccode/emccode.github.io/wiki/Sample-README.md) as a skeleton for your project.

On the topic of licensing, all contributions or projects to which EMC CODE is asked to link must have a valid OSS licensing model.  This end, all contributions will be received under the Developer Certificate of Origin (“DCO”) in conjunction with one of the following-

Contributions destined for an existing open source project should be licensed according to the terms associated with that existing open source project (e.g., if the contribution is for OpenStack or Hadoop, then the contribution should be licensed under Apache 2.0); or 
All other contributions should be licensed under the MIT license.  Lieu of the MIT license, you may use the BSD two or three clause license.
 
For example, if one is going to contribute code under the DCO + MIT, the code comments (or license file) associated with the contribution must include the following-

“The MIT License (MIT)
Copyright (c) [Year], [Company Name (e.g., EMC Corporation)]
Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:  The above copyright notice and this permission notice shall be included in  all copies or substantial portions of the Software.
THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

This code is provided under the Developer Certificate of Origin- [Insert Name], [Date (e.g., 1/1/15]”
Projects linked to by EMC CODE should license their project code under a license that is recognized by the Open Source Initiative as compliant with the Open Source definition. 
In addition to identifying an open source license in the documentation, all Git Commit messages associated with a contribution must identify the type of contribution (i.e., Scripting, Tool Creation/ Enhancement, or Other).


### Step 3 – Open Testing
It will be important to ensure that the code has been tested against many 
situations and limitations are well known before it is published to EMC 
CODE. Having the code successfully used already is a big plus in terms of 
ensuring this step is satisfied.  If code is continually being updated during a 
testing period, ensure branching is being used or the latest commit is the 
desired test candidate.

How many people have tested the code? Is it being used on a continuous 
basis? Have you received any feedback from the users? How long as the 
code been published? Does the code pose any risks to a customer?

### Step 4 – Verify EMC Requirements
Code that is hosted or linked to/from the EMC CODE site may be viewed by 
some and materialize as supported in some ways. It is important that there is a support statement that speaks to a community driven process - the [EMC CODE Google-Groups](https://groups.google.com/forum/#!categories/emccode-users) page or [#emccode on freenode](http://webchat.freenode.net/?channels=emccode) - and lack of formal (EMC Corporate) service level agreements (SLAs). Although there are no SLAs, the community does expect involvement from code authors so you must be willing to answer questions about your code.

### Step 5 – Publish to EMC CODE
The last step is to get the code published to the EMC CODE Github site. There are three options in this stage.

1. For projects that will be controlled by the EMC CODE team, the existing repo should be cloned and re-initialized.
2. If the submitter will maintain the project, the EMC CODE Github account will maintain a fork and update the fork upon request.
3. Otherwise, a simple link may be used to recognize other Github repos where the author maintains all aspects of the releases.