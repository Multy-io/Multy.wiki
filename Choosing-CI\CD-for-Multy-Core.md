# Preamble #
In order to ensure best quality and compatibility, we need to build CoreLib for target platforms, and unit test on target hardware (or emulate that as close as possible).
In order to do that in automated fashion, we need some kind of service that integrates with GitHub and does that without human interaction.

# Requirements # 
* CI is free or cheap (less than 50$/month), we are going to have around 5-10 PRs a week.
* Integrates well with github (https://github.com/AppsCrunch/Multy-Core):
  * build-test errors can be seen in PR or added as an issue in github (if build is run on master)
  * build should be triggered for
    * new PR (run on PR's branch)
    * PR update
    * PR submit: run on merged target+PR **BEFORE** actually merging (ideally, won't allow to merge if there is an issue)
    * PR merge (post-merge on target branch)
    * manually for specified repo/branch/revision (LOW priority)
* CI can build and test core lib (native library + test app + runs test, both for Debug and Release versions) against :
  * Android
  * iOS
  * Desktop (LOW PRIORITY)
* **IMPORTANT**: Android and iOS builds has to be run from same repo, preferably simultaneously.

# Current load #
as of today, for 4 months of active development, stats are

| Project | Commits | PRs | avg. PRs per month | avg. PRs per week |
|---------|---------|-----|--------------------|-------------------|
| Multy-Core | 98   | 50  | 12.5 | 3.125 | 
| Multy-iOS  | 363  | 24  | 6 | 1.5 |
| Multy-Android | 138 | 142 | 34.5 | 8.625 |
| Total | 599 | 314 | 78.5 | 19.625 |

Assuming that PRs on average takes 3 iterations and 2 builds per PR (feature branch + merged to master) + 1 build of merged PR, we estimate 7 builds per PR. That gives:

| Project | CI/CD builds per week | CI/CD builds per month |
|---------|---------------------|----------------------|
| Multy-Core | 21.875 | 87.5 |
| Multy-iOS | 10.5 | 42 |
| Multy-Android | 60.375 | 242.2 |
| Total | 92.75 | 371.2 |

# Selecting CI/CD #
For the initial list of CI/CD solutions, we'd refer [wiki](https://en.wikipedia.org/wiki/Comparison_of_continuous_integration_software) and [google](https://www.google.by/search?rls=en&q=android+ios+continuous+integration). 

## Additions to wiki list ##
In the list below, we'll mention only those candidates that are not listed on wiki.

| Name     | URL | Type |
|----------|-----|------|
| Bitrize  | https://www.bitrise.io | Hosted |
| Codeship | https://codeship.com | Hosted |
| Nevercode | https://nevercode.io/ | Hosted |


## Rejects ##
Before we even begin selecting candidates, let's narrow down the scope by rejecting groups of CI\CD that definitely do not fulfill our needs. As we strive to reduce complexity of maintaining CI\CD, it is worth to utilize the hosted solution, since that has the lowest time to set up and maintenance burden. Also that reduces the cost of ownership significantly. Hence we ditch all non-hosted solutions, from the remaining list of CI\CD, let's also exclude solutions that do not support Android and iOS builds\runs out of the box, since those are our target platforms.
 
|Competitor|Reason to reject|
|----------|----------------|
| Any non-hosted CI/CD | Configuration complexity \\ Need to maintain nodes |
| AppVeyor | Windows-only builds, no support for Android nor iOS |
| Vexor | Android and iOS are not supported (or no support declared in docs) |
| Semaphore | Android and iOS are not supported (or no support declared in docs) |
| Codeship | No support for iOS and Android |


## Candidates shortlist ##
Even since we have rejected all non-hosted solutions, Jenkins is still in this list due to it's enormous popularity, also it provides a point of reference for other solutions.

|Name|Supported OSes|Pricing|Pros|Cons|Docs|
|----|--------------|-------|----|----|----|
| Jenkins | Any, but you have to run a Jenkins slave by yourself | 0$ (but no free support <br/>and you have to rent or buy slaves) | Flexible | - Maintaining Jenkins slaves,<br/> - no docs for iOS builds <br/> - hard to config | https://wiki.jenkins.io/display/JENKINS/Use+Jenkins |
|[Circle CI](http://circleci.com)| Mac, Linux, [iOS, Android](https://circleci.com/blog/announcing-ios-and-android-support) (Building on Mac) | [40$/mo](http://circleci.com/pricing/#build-os-x)| yml config, CI/CD as Service | ? | https://circleci.com/docs/1.0/android/ https://circleci.com/docs/1.0/ios-builds-on-os-x | 
| Nevercode | iOS \\ Android | [124$/mo + VAT](https://nevercode.io/pricing/) | ?? | ?? | [iOS](https://developer.nevercode.io/docs/building-ios-apps)<br/> [Android](https://developer.nevercode.io/docs/building-android-apps)|
|Gitlab| [iOS](https://about.gitlab.com/2016/03/10/setting-up-gitlab-ci-for-ios-projects/)<br/> [Android](https://about.gitlab.com/2016/11/30/setting-up-gitlab-ci-for-android-projects/)| $0/m | | Have to switch GitHub for GitLab to host the code| |
| BuddyBuild | iOS <br/> [Android](https://docs.buddybuild.com/quickstart/android/) | [$79/mo](https://www.buddybuild.com/pricing#starter) | | | https://docs.buddybuild.com |
| Travis CI | [iOS](https://docs.travis-ci.com/user/languages/swift/) <br/> [Android](https://docs.travis-ci.com/user/languages/android/) | Free | yaml config |  - 30min limit per build <br/> - 1 concurrent job </br> | https://docs.travis-ci.com |
| Bitrize  | iOS, Android | [50$/mo](https://www.bitrise.io/pricing) | | | http://devcenter.bitrise.io |

### Docs ### 
| Name | Doc quality | Stackoverflow Q&A | + Android | + iOS |
|------|-------------|-------------------|-----------|-------|
| TravisCI | good |  2815 | 154 | 64 |
| BuddyBuild | good | 11 | 3 | 6 |
| Bitrize | Ok | 35 | 12 | 12 |
| Circle CI | ? | 610 | 67 | 16 |
| Nevercode | ? | 0 | 0 | 0 |

# Conclusion #
We've chosen TravisCI due to its price (essentially it is free), ability to run builds on several OSes and simultaneously (see matrix and [multi-os](https://docs.travis-ci.com/user/multi-os/)) and great support from community. 

### Sources ###
* https://github.com/Appscrunch/Multy-android
* https://github.com/Appscrunch/Multy-iOS
* https://github.com/Appscrunch/Multy-Core
* https://en.wikipedia.org/wiki/Comparison_of_continuous_integration_software
* https://gist.github.com/rmoriz/5296881
* https://fastlane.tools
* https://medium.com/xcblog/olympics-of-top-5-cloud-ios-continuous-integration-servers-fcaa6c79468d