This document is intended to lay out a roadmap of development milestones. If you're looking for general development principles, please see [[Planning: Development]], and if you're looking for a storming document of possible features and ideas to incorporate into this roadmap, please see [[Planning: Features]].

## 1.0

#### Components

###### People

* Login with Shibboleth or GitHub or LinkedIn via OAuth2
  * Bridging Shibboleth to OAuth 2 via [ebollens/shib-oauth2-bridge](https://github.com/ebollens/shib-oauth2-bridge)
  * Prepopulate fields as possible
* Association with ideas, idea votes, projects, project tasks and organizations
* Profiles for each person including (and editing ability for the person themselves):
  * Name, email, phone, title, department and bio (with Markdown support)
  * GitHub, LinkedIn and Twitter accounts
  * Competencies list, where new competencies can be added into the system by any user, but when selecting skills, prompted to pick from a list of ones that have already been defined
* Search by:
  * Organization
  * Competencies
  * String where weighted search across all fields using Elasticsearch
* Sort by:
  * Name
  * Organization
  * Number of ideas
  * Number of projects
* Admin ability to edit any user with the same capabilities as the user themselves has
* Private message conversations between two or more users (no limit on the number of participants)

###### Organizations

* One of the [parts of the UC](http://www.universityofcalifornia.edu/uc-system/parts-of-uc), including the campuses and those parts not otherwise affiliated with a particular campus:
  * UCB, UCD, UCI, UCLA, UCM, UCR, UCSD, UCSF, UCSB, UCSC, UCOP, LBL, LNL, LANL, ANR, UCH (and maybe CDL, UCL, UCDC, UCMC, etc.)
* Get a list of people on the system for any organization

###### Ideas

* Create an idea
* Ideas include:
  * Founder :bowtie: 
  * Description (with Markdown support)
  * Two levels of supporters:
    * :star: would participate if it became a project
    * :+1: is in favor of someone doing this
  * Comments with support for replies (cyclical association)
    * Can be deleted by admins, but not by founder
  * Status - forming, storming, norming, performing - where if started, link to associated project
  * Useful competencies
  * Categories
* Search for ideas by:
  * Competency
  * Campus
  * Mission Category
  * String where weighted search across all fields using Elasticsearch
* Order ideas by :star: or :+1: 

###### Projects

* Project details
  * Founder(s) :bowtie: (vanity title - otherwise no different than coordinator)
  * Coordinators(s) :shipit:  
  * Contributor(s) :star:
    * One-liner they control about their role on the project
  * Supporter(s) :+1: 
  * Incepting idea(s)
  * Description (with Markdown support)
  * Competencies sought
  * Links to website, GitHub, BitBucket, Gitter, Slack, etc. (**TO GROUP: any missed?**)
  * Badges for Travis CI, Code Climate, Gemnasium, Coveralls, RubyGems, NPM, PyPI, Bower, Scrutinizr, Semaphore, etc. (**TO GROUP: any missed?**)
  * Categories of Mission
* Project tasks
  * Target date(s) for the task
* People may request to join the project
  * They state how they want to be involved
  * Request goes to coordinator(s) to be approved
  * Coordinator(s) may directly add users to the project as well
* People may request to participate on a project task
  * By definition, this will involve them first joining the project per the previous bullet
  * When a request goes out here, includes their commitment to a deliverable or hours over the next X months (**TO GROUP: ambiguous in definition**)

###### Events (if time allows)

*Scope of work to defined at such time as the others are completed ahead of schedule, and time still exists before the due date of the beta. Otherwise, this will be pushed back to a second release.*

#### Infrastructure

* Chef manifests for automated deployment
* Production environment on AWS at launch:
  * 1 Ruby web server
  * 1 MySQL DB server
  * 1 Elasticsearch node
* Additional test environment running all services on one node
* Shipping code:
  * Continuous deployment to test server for fast feedback cycle
  * Tags for production server set through Chef manifest

#### Timeline

* Beta by Feburary ITLC Meeting

## 1.x

#### Possible Components

* News
* Forums
* Community Timeline
* Badges/awards
* Chat rooms
* Forum

**See [[Planning: Features]] for storming these**