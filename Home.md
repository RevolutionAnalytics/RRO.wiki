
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

* Revolution R Open.app uses Mac Accelerators for performance, instead of the intended MKL. (The command-line application R uses MKL as intended. Using RRO from RStudio also uses the MKL.) For this reason, the Revobase package isn't available when running Revolution R Open.app.
* The installer is large on Mac. (This is because two R frameworks are installed: R.framework which uses Accelerators; and RRO.framework, which uses MKL.)
* After installing R on top of Revolution R Open, the Revolution R Open banner message may still appear when starting R. ([Uninstall RRO](http://mran.revolutionanalytics.com/documents/rro/installation/#revorinst-uninstall) before installing R to avoid this problem.)
* On one Mac system we have encountered errors like `"Intel MKL FATAL ERROR: Error on loading function"` for simple math operations (e.g. `A %*% A`). If this happens to you, please let us know so we can track this down.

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