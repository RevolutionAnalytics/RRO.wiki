
![alt RRO-Logo](http://mran.revolutionanalytics.com/assets/img/ClarkHead.png)

**Welcome to the RRO development wiki!**

This wiki is where we maintain living documents relevant to those who are interested in contributing code or feedback to RRO. 

The official documentation is hosted on [mran.revolutionanalytics.com](http://mran.revolutionanalytics.com/open).
<hr>
### NEWS File
http://mran.revolutionanalytics.com/news/

<hr>
### Next RRO Release (8.0.1-beta)

**Known Issues (draft)**

(Upon tagging this release, move content to https://github.com/RevolutionAnalytics/RRO/releases/tag/v8.0.1-beta)

* The MKL linking issue remains when launching Revolution R Open.app (Issue #27):
  - Include two frameworks
    - RRO (with MKL)
    - R (without MKL)
  - /usr/bin/R links to RRO framework
  - Runnng RStudio links to R app and RRO framework
  - Running RGUI.app will get standard R framework
* RevoBase not installed on Mac R.framework, so not available in R-app Gui on Mac
* ...

<hr>
### Current RRO Release (8.0.0-beta)
+ [GitHub release page](https://github.com/RevolutionAnalytics/RRO/releases/tag/8.0-Beta)


<hr>
### Past RRO Releases
**None yet**

<hr>
### Get Involved

<hr>
- Link --> Deprecation Policy (TBD)
- Link --> Contribution Standards (TBD)