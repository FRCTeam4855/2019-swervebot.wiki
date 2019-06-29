# Action Queues and ActionQueue.java

## Overview 

The Action Queue framework was designed to make it easier to perform a list of time-based functions without writing big, cumbersome, time-based blocks in Robot.java. The framework allows for any number of these lists, referred to as Action Queues, to be created upon robot initialization with an unlimited number of actions, and for multiple Action Queues to be run at the same time. All different types of actions are defined in the ActionQueue.java file along with a keyword by which to refer to them with, and more actions can be added at the discretion of the programmer.

It is important to remember that the act of physically performing each action is done on the robot object's end, so all code for actually completing an action is contained in Robot.java (see the very bottom of the program).

## Using the framework

To create an Action Queue for later use, create it along with all your motor controllers and initial variables.

`ActionQueue myQueue = new ActionQueue();`

It is recommended that, for easily starting or stopping all queues at once, an array of all Action Queues is created.

`ActionQueue myQueues[] = {
new ActionQueue(),
new ActionQueue(),
new ActionQueue()
};`