Welcome to the SANS540 wiki!

Whoami - Command line identification

Puma scan - C sharp static analysis tool

Section 1 DevOps Security Automation.

Workflows helps with tool chain and security controls. Automated workflow.




![Screenshot 2022-11-12 123617](https://user-images.githubusercontent.com/118071335/201487186-9caabcaa-e6d5-4b63-8a1a-2d2ca9677059.jpg)


Run commands to validate vCPU quota:


aws service-quotas get-service-quota --service- code ec2 --quota-code L-1216C47A | jq 'Quota.Value'


----------------------------------------------------------------------------------------------------------------------------

Go to sansurl.com/sans-setup-videos


----------------------------------------------------------------------------------------------------------------------------

Section 1.2 DevOps & Security Challenges

CALMS is common leans for understanding DevOps and for driving DevOps change.

Your organization succeeds when it reaches "CALMS"

Culture: People come first
Automation: Rely on tools for efficiency and repeatability
Lean: Apply lean engineering practices to continuously learn and improve
Measurement: use data to drive decisions and improvements
Sharing: Share ideas, information, and goals across silos

------------------------------------------------------

Devops Unicorns

Nextflix - CHAOS Engineering

Amazon - 

Google -

Twitter -

Etsy - 


----------------------------------------------------------------------------------------------------------------------

CALMS Culture - Failures are accepted and expected.

NoOps- Developers are responsible for deploying, monitoring, and supporting their services.

Continuous development with guard rails - build in responsible defaults and automated checks

Chaos Engineering - Failures will happen, always be prepared.


Everything is code and check it into version control.

Amazon does 50 million changes in 2014.  More than one change every second every day
Dozens of data centers, over 1 million servers

Modern ways of the Kanban board

Trello is a modern online Kanban board.

Goals of lean engineering.

Lean at ING group.  Went from infrastructure setup time 200 days to 2 hours.

MTTR recovery window instead of MTTF (Time to failure)

CALMS - Measurement at Etsy.  Continuous Deployment - From 2x/week to 50x / day


DEVOPS Culture Resources

* the phoenix project
* 5 dysfunctions of a team
* Lean Enterprise
* Building a DevOps Culture
* The Unicorn Project


--------------------------------------------------------------------------------------------------------------------------

Step 1 , learn gitlab

GIT based version control systems

DM Repositories has a jenkins file and a dockerfile

Learn about CI/CD pipelines.

learn how Jenkins works specifically.

The most common version control systems include:

Github , Azure DevOps, Gitlab, Bitbucket.

------------------------------------------------------------------------

Dictionary:

Repository - History and all branches, compressed (local and remote)

Branch - Pointer to a snapshot of your changes

Working tree - Checked-out branch; Files ready to edit

Staging area - File change snapshots waiting to be committed to repository

Key actions:

Clone: Make a local copy of a remote repository

Add: Snapshot of a changed file from the working tree

Commit: Update the repository with the changes in the staging area

Push/ pull : Exchange data between remote and local repos

----------------------------------------------------------------------------------------------------------------------------------

Left off at 1.3 DevOps Toolchain - 5: Git Concepts





















