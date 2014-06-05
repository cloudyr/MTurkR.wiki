Welcome to **MTurkR** - the open-source R Package that provides access to the [Amazon Mechanical Turk](https://requester.mturk.com/) (MTurk) [Requester API](http://docs.aws.amazon.com/AWSMechTurk/latest/AWSMturkAPI/Welcome.html).

This wiki is a source of documentation for developers and users who are working with (or contributing to) the MTurkR project.

## Package installation

The latest stable release of MTurkR can be installed from your local CRAN mirror and loaded using:
```R
install.packages("MTurkR")
library("MTurkR")
```

The latest development release can be installed from GitHub using [devtools](https://github.com/hadley/devtools):
```R
# install.packages("devtools")
library("devtools")
install_github("leeper/MTurkR")
library("MTurkR")
```

## Quick navigation
* Basic Tutorials
  * [Creating HITs](HITs)
  * Qualifications
    * [Using Qualifications as a Soft Worker Block](Qualifications-as-Blocks)
    * [Using Javascript as a Soft Worker Block](Soft-Block-Javascript)
    * [Creating Qualifications and AnswerKeys](Qualification-Tests)
    * [Pre-Screening Workers with Qualification Tests](Qualification-Tests-for-Worker-Pre-Screening)
  * [Contacting Workers](ContactWorkers)
  * [Automatic scoring with HIT and Assignment Review Policies](Review Policies)
  * [Checking the status of your HITs](HIT Status)
  * [Requester statistics and worker statistics](Statistics)
* Addressing common issues
  * [Reversing A Rejected Assignment](Reversing-A-Rejected-Assignment)
  * [Paying Workers for Unsubmitted HITs](Paying-Workers-for-Unsubmitted-HITs)
  * [Connecting MTurk to off-site survey tools](Surveys)
* Interactive Wizard Documentation
  * [Graphical Wizard](Wizard-Graphical)
  * [Simple Text Based Wizard](Wizard-Text-Based)
* [Mimic batch features of Requester UI](Batches)
* [Check your TurkOpticon reviewer ratings from R](Turkopticon)

## Other off-site code examples

* [CRAN Documentation](http://cran.r-project.org/web/packages/MTurkR/MTurkR.pdf)
* Examples in an introductory article: "[Crowdsourcing with R and the MTurk API](http://polmeth.wustl.edu/methodologist/tpm_v20_n2.pdf)" in *The Political Methodologist* 20(1):2-7.
* Examples from a blog post by Solomon Messing: "[Streamline Your Mechanical Turk Workflow with MTurkR](http://solomonmessing.wordpress.com/2013/06/24/streamline-your-mechanical-turk-workflow-with-mturkr/)

## Places to get help with MTurk ##

* The [Amazon Mechanical Turk Blog](http://mechanicalturk.typepad.com/)

* For help from workers or to advertise HITs/recruit workers, visit:
  * [MTurk Forum](http://mturkforum.com/)
  * [TurkerNation](http://www.turkernation.com/)
  * [The MTurk subreddit](http://www.reddit.com/r/mturk) or [Hits Worth Turking For](http://www.reddit.com/r/HITsWorthTurkingFor/)
  * [mturkgrind](http://www.mturkgrind.com/forum.php) and [its associated subreddit](http://www.reddit.com/r/mturkgrind/)

* What are workers talking about? Check out [mTurk Lingo](http://mturklingo.com/), the urban dictionary for MTurk.

* For feedback on you and your HITs from workers, visit [TurkOpticon](http://turkopticon.differenceengines.com/) or [retrieve your reviews directly in R](TurkOpticon).

* Post your question on [Stack Exchange](http://stackoverflow.com/questions/tagged/mechanicalturk+r) or the [AWS Developer Forum](https://forums.aws.amazon.com/forum.jspa?forumID=11)

Comments, feedback, bug reports, and suggestions on MTurkR are welcome [via email](mailto:thosjleeper@gmail.com?subject=MTurkR) and [on GitHub](https://github.com/leeper/MTurkR/issues)
