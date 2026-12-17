# Lab 7
A producer makes work and puts in onto a queue for a consumer to carry out work

The work was requeued after it failed

The unack count increased when a worker took an item

It says that the request was sucsefull but that the work may not have been completed yet

The endpoint can do other work while it waits for an item from the queue

No only took two items off the queue to do

Two consumers and only ever two unacknoldged items on the queue

The message is requeued after one worker stoped. The message is then delivered again to another worker.

It can allow other requests to be processed if one request is waiting on something else.