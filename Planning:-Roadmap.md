This document is intended to lay out a roadmap of development milestones. If you're looking for general development principles, please see [[Planning: Development]], and if you're looking for a storming document of possible features and ideas to incorporate into this roadmap, please see [[Planning: Features]].

## 1.0

#### Components

* People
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
  * Search by 
  * Admin ability to edit any user with the same capabilities as the user themselves has
* Organizations
  * One of the [parts of the UC](http://www.universityofcalifornia.edu/uc-system/parts-of-uc), including the campuses and those parts not otherwise affiliated with a particular campus:
    * UCB, UCD, UCI, UCLA, UCM, UCR, UCSD, UCSF, UCSB, UCSC, UCOP, LBL, LNL, LANL, ANR, UCH, CDL, UCL, UCDC, UCMC
  * Get a list of people on the system for any organization
* Ideas
  * Create an idea
  * Ideas include:
    * Founder
    * Description (with Markdown support)
    * Two levels of supporters:
      * :star: would participate if it became a project
      * :+1: is in favor of someone doing this
    * Comments with support for replies (cyclical association)
      * Can be deleted by admins, but not by founder
    * Status - forming, storming, norming, performing - where if started, link to associated project
    * Useful competencies
  * Search for ideas by:
    * Competency
    * Campus
    * String where weighted search across all fields using Elasticsearch
  * Order ideas by :star: or :+1: 
* Projects
* Events

#### Timeline

* Beta by Feburary ITLC Meeting