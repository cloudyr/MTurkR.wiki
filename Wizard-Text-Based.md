Introduction to the Simple Wizard (Text Based)
=========
This is an introduction to the [MTurkR] Simple Wizard, all of these screenshots were taken in Rstudio using MTurkR v0.4



**Table of Contents**
* [Getting Stated]
* [Introduction to the Simple Wizard]
 * [Check Account Balance]
 * [Contacting Workers]


### Getting Started with MTurkR
There are a few steps you'll need to complete before you start working with MTurkR, after getting your AWS security credentials you'll be able to start working with MTurkR. All screenshots in this tutorial were taken in RStudio.

![](http://www.kylehamilton.com/files/mturkR/4.png)
* First you need to acquire your security credentials from Amazon
* They can be found on the Amazon Web Services site aws.amazon.com
* Once you get your credentials keep them in a safe spot, **you can only download them once**

***

![](http://www.kylehamilton.com/files/mturkR/5.png)
* Click on Access Keys 
* In the bottom left hand side there will be a button that says “Create New Access Key” click this and the following window will pop up 


***

![](http://www.kylehamilton.com/files/mturkR/6.png)
* Once you create a new key pair you will need to download the .csv file, make sure you save this file **you will only be able to download this file once**

***

![](http://www.kylehamilton.com/files/mturkR/7.png)
* Your keys should look something like this
* Now you are ready to start working with the Wizard
* The Excel file that you download will have two numbers in it, one will be the AWSAccessKeyId and the other is the AWSSecretKey.

***

### Introduction to the Simple Wizard (Text Based)

![](http://www.kylehamilton.com/files/mturkR/8.png)
* To start with the text based wizard you must use the command mturkr.wizard(“simple”)
* Copy and paste your AWS Access Key ID and the Secret Access Key, then this menu should pop up

***
####Option 1: Check Account Balance 
![](http://www.kylehamilton.com/files/mturkR/1-1.png)
* This command will allow you to see how much money is left in your MTurk account, this will only show how much you have in your requester account and will not count any money you've earned doing HIT's.

***

####Option 11: Contacting Workers  
* All of your workers on MTurk are anonymous and have ID numbers.
* If you are sending messages to multiple workers you can just copy and paste their worker ID numbers from excel right into R and it’ll send it to them.

![This is an example of sending a message to a single worker](http://www.kylehamilton.com/files/mturkR/9.png)
* This is what it looks like to send a message to a single worker.

![](http://www.kylehamilton.com/files/mturkR/50.png)
* This is what it looks like to send a message to multiple workers.

![](http://www.kylehamilton.com/files/mturkR/10.png)
* This is what the message looks like to your workers.
 

[Getting Stated]:https://github.com/leeper/MTurkR/wiki/Wizard-Text-Based#wiki-getting-started-with-mturkr
[Introduction to the Simple Wizard]:https://github.com/leeper/MTurkR/wiki/Wizard-Text-Based#wiki-introduction-to-the-simple-wizard-text-based-1
[Check Account Balance]:https://github.com/leeper/MTurkR/wiki/Wizard-Text-Based#wiki-option-1-check-account-balance
[Contacting Workers]:https://github.com/leeper/MTurkR/wiki/Wizard-Text-Based#wiki-option-11-contacting-workers
[MTurkR]:http://thomasleeper.com/MTurkR/
    