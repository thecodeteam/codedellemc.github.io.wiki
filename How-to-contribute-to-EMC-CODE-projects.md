## What are we looking for in EMC CODE projects?
---------------------------------------------
The EMC CODE team is looking for projects that maximize the EMC 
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
the project, by sending an email to emccode@emc.com.

### Stage 1 – Open Development
We encourage open development and collaboration using Github.com and 
personal repositories. The use of Github repos helps emphasize good 
coding, establishing the baseline for how to maintain published code 
moving forward, and ensure the contents of a project are not sensitive ahead of time.

*“If it’s not on Github, it doesn’t exist.” – The general consensus among 
open-source developers and the modern software industry.*

Prior to submitting a request to EMC CODE, the project should be published 
to Github via a personal account/repo.

### Stage 2 – Documentation & licensing
It is important to ensure a repo has proper documentation to describe the 
work and make it as useful as possible. There is an expectation that the 
instructions to get the code up and running are simple, concise, and 
accurate. If relevant there should also be documentation that helps 
someone take advantage of the code outside of prescribed situations 
included as examples.

*“If documentation isn’t in markdown, I’m worried.” – A startup developer*

Is the documentation in Markdown format?  Is it organized in a meaningful 
way? Is there a problem statement, expectations of code usage, 
requirements, dependencies, install instructions, and examples in place? Is 
there recognition/first contributors, references to other code, licensing and 
support statements in place?

Please use [Sample README.md](https://github.com/emccode/emccode.github.io/wiki/Sample-README.md) as a skeleton for your project.

All projects must have a valid OSS licensing model. In many cases, Apache 2 will be the most appropriate, [see example here](https://github.com/emccode/vagrantspice/blob/master/LICENSE) and [more info on licenses here](http://choosealicense.com/), but feel free to ask the EMC CODE team if you have any questions.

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

**[IMPORTANT]** Code that is published publicly specifically relating to EMC products must not contain the usage of non-public interfaces or things that can create supportability problems for those using the code. If there are concerns here, they must be clearly documented and may require EMC Legal review.

### Step 5 – Publish to EMC CODE
The last step is to get the code published to the EMC CODE Github site. There are three options in this stage.

1. For projects that will be controlled by the EMC CODE team, the existing repo should be cloned and re-initialized.
2. If the submitter will maintain the project, the EMC CODE Github account will maintain a fork and update the fork upon request.
3. Otherwise, a simple link may be used to recognize other Github repos where the author maintains all aspects of the releases.