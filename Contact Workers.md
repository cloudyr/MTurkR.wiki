# Contacting Workers #

**MTurkR** provides one function to contact workers, but the function can be used in several different ways depending on your workflow. In any case, MTurk limits a requester to contacting workers who have completed an assignment for them in the past. This means that a requester cannot contact workers who have started but returned assignments, nor any other worker (this is to prevent spam).

## Contacting one worker ##

The simplest way to use `ContactWorkers` is to contact a single worker. To do so, one simply needs to supply a WorkerId, email subject line, and email body message.

## Contacting multiple workers as a batch ##

If you want to contact a number of workers with an identical subject line and message, the best way is to use the "batch" mode of `ContactWorkers` (which is *not* the default). This dramatically reduces the number of API calls necessary to contact workers (thus reducing the amount of time needed to execute the operation) by a factor of about 100. The downside is that subject line and message cannot be customized for each worker.

## Contacting multiple workers with individualized messages ##

If customized subject lines or messages are needed, then `ContactWorkers` can be used to send individualized messages to any number of workers. The function is vectorized, so one simply needs to supply a vector of WorkerIds, an equal length vector of subject lines, and an equal length vector of message bodies. Subject lines and message bodies can also be specified as single-element character vectors, which are internally duplicated for each worker. This quite literally repeats a single [NotifyWorkers](http://docs.aws.amazon.com/AWSMechTurk/latest/AWSMturkAPI/ApiReference_NotifyWorkersOperation.html) API call for each specified worker, making it much slower than using "batch" mode.