Welcome to **MTurkR** - the open-source R Package that provides access to the [Amazon Mechanical Turk](https://requester.mturk.com/) (MTurk) [Requester API](http://docs.aws.amazon.com/AWSMechTurk/latest/AWSMturkAPI/Welcome.html).

This wiki is a source of documentation for developers and users who are working with (or contributing to) the MTurkR project.

![MTurkR Workflow](http://i.imgur.com/LUBSa9z.png)

## Quick navigation
* Basic Tutorials
  * [Installing MTurkR](Installation)
    * [Troubleshooting](Troubleshooting)
  * Creating HITs
    * [Creating Single HITs](HITs)
    * [Bulk HIT Creation](BulkCreate)
    * [HIT Design Considerations](HITDesign)
    * [Modifying Live HITs](ChangeHITType)
    * [Circumventing MTurk Pricing Structure for Large Batches](Circumventing-Batch-Pricing)
    * [Collecting browser metadata in a HIT](Collecting-Browser-Metadata-in-HIT)
  * Qualifications
    * [Using Qualifications as a Soft Worker Block](Qualifications-as-Blocks)
    * [Using Javascript as a Soft Worker Block](Soft-Block-Javascript)
    * [Creating Qualifications and AnswerKeys](Qualification-Tests)
    * [Pre-Screening Workers with Qualification Tests](Qualification-Tests-for-Worker-Pre-Screening)
    * [Handling Qualification Requests](Qualification-Requests)
  * [Contacting Workers](Contact-Workers)
  * [Using Notifications to Monitor HIT Activity](Notifications)
  * [Automatic scoring with HIT and Assignment Review Policies](Review Policies)
  * [Checking the status of your HITs](HIT Status)
  * [Requester statistics and worker statistics](Statistics)
* Common use cases
  * [Reversing A Rejected Assignment](Reversing-A-Rejected-Assignment)
  * [Paying Workers for Unsubmitted HITs](Paying-Workers-for-Unsubmitted-HITs)
  * [Connecting MTurk to off-site survey tools](Surveys)
  * [Randomizing the content of a HIT](Randomization)
  * [Dynamically assigning access to HITs](Dynamic-Qualifications)
  * [Multi-wave studies](Panels)
* Interactive Wizard Documentation
  * [Graphical Wizard](Wizard-Graphical)
  * [Simple Text Based Wizard](Wizard-Text-Based)
* [Mimic batch features of Requester UI](Batches)
* MTurk Requester Ethics
  * [How much do your HITs pay per hour?](Wages)
  * [Check your TurkOpticon ratings](Turkopticon)

## Other off-site code examples

* [CRAN Documentation](http://cran.r-project.org/web/packages/MTurkR/MTurkR.pdf)
* Examples in an introductory article: "[Crowdsourcing with R and the MTurk API](http://polmeth.wustl.edu/methodologist/tpm_v20_n2.pdf)" in *The Political Methodologist* 20(1):2-7.
* Examples from a blog post by Solomon Messing: "[Streamline Your Mechanical Turk Workflow with MTurkR](http://solomonmessing.wordpress.com/2013/06/24/streamline-your-mechanical-turk-workflow-with-mturkr/)
* Tutorial from Kyle Dropp for running multi-wave panels using Qualtrics: "[Administering Panels on Amazon Mechanical Turk: A Guide to Within-Subjects Experiments](http://www.weebly.com/uploads/1/2/0/9/12094568/panels.pdf)"
* [https://github.com/leeper/mturkr-article](https://github.com/leeper/mturkr-article) contains slides and article materials for various MTurkR publications and talks.

## Places to get help with MTurk ##

* The official [Amazon Mechanical Turk Blog](http://mechanicalturk.typepad.com/)

* [mturk tracker](http://www.mturk-tracker.com/#/general) provides statistics about HITs and workers in the MTurk marketplace

* For help from workers, to advertise HITs/recruit workers, or see what MTurk workers are thinking and saying about MTurk visit:
  * [TurkerNation](http://www.turkernation.com/) (also [on Twitter](https://twitter.com/TurkerNational))
  * [MTurk Crowd](http://www.mturkcrowd.com/)
  * [MTurk Forum](http://mturkforum.com/)
  * [MTurkWiki Forum](http://mturkwiki.net/forum/index.php)
  * [The MTurk subreddit](http://www.reddit.com/r/mturk) or [Hits Worth Turking For](http://www.reddit.com/r/HITsWorthTurkingFor/) (also [on Twitter](https://twitter.com/HWTurking4))
  * [mturkgrind](http://www.mturkgrind.com/forum.php) and [its associated subreddit](http://www.reddit.com/r/mturkgrind/)
  * [Dynamo](http://www.wearedynamo.org/), an Turker activist group, who have a set of worker-written [Guidelines for Academic Requesters](http://wearedynamo.org/Guidelines_for_Academic_Requesters.pdf)

* What are workers talking about? Check out [mTurk Lingo](http://mturklingo.com/), the urban dictionary for MTurk.

* For feedback on you and your HITs from workers, visit [TurkOpticon](http://turkopticon.differenceengines.com/) or [retrieve your reviews directly in R](TurkOpticon).

* Post your question on [Stack Exchange](http://stackoverflow.com/questions/tagged/mechanicalturk+r) or the [AWS Developer Forum](https://forums.aws.amazon.com/forum.jspa?forumID=11)

Comments, feedback, bug reports, and suggestions on MTurkR are welcome [via email](mailto:thosjleeper@gmail.com?subject=MTurkR), [on Twitter](https://twitter.com/thosjleeper), and [on GitHub](https://github.com/leeper/MTurkR/issues)
