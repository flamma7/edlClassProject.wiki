# State Machine Documentation
## Brief
There are two levels of state machines (SM): **mission level** and **task level**. The mission level SM controls transitions between different task SMs. Each task respectively is its own SM. That is to say, the mission SM's states are SMs themselves, but the task SMs, pictured in green, are just states. 99% of the logic of what the sub does is in the green. 

Let's add some nomenclature: the red are called **states**. The green are called **objectives**. That is to say the mission SM's states are tasks, and the tasks' states are objectives.

Let's look at the Start Gate SM. It has 2 objectives: Search and Attack. 

## Launching
```
roslaunch state_machine state_machine.launch
```
## Structure & Functionality

## Configuration
In mission_config/config/mission_config.yaml the state machine can be configured via multiple parameters.
First, the **mission_tasks** parameter tells the sub which tasks to do. Tasks can be included in the tasks: parameter, but if they are not listed in mission_tasks the state machine will not execute them.

Second, inside the tasks: parameter each task is listed along with the tags: prior, search_alg, failed_repeat, and object_localizers. The **prior** is the [x,y,z] coordinate of where we initially think the task is located. If the task implements the search objective, it will first go to the prior. The **search_alg** is a string of the search algorithm the search objective should use. Currently, only "simple" is allowed. Each task can exit in one of two ways: task_success or task_aborted. In the case of _task_success_ we simply transition to the next task. The **failed_repeat** indicates the response the task should take to a _task_aborted_. If true the mission SM will attempt the task again until we get a task_success response and transition. 

## Writing Your Own Task
Note for the reader, this structure may seem complex at first, but remember this structure is design to ultimately aid the programmer! Stick with learning it, and you'll be able to truly take advantage of the power in this design. Tasks inherit from the abstract class Task in task.py, which in turns inherits from smach.StateMachine. This ultimate inheritance from smach.StateMachine gives tasks all their SM powers. The extra layer of inheriting from an abstract class Task instead of directly inheriting from smach.StateMachine is purely to guide the programmer's writing of a task as discussed below. 

The abstract class Task requires the programmer to implement 3 methods: **initObjectives()**, **linkObjectives()** and **initMapperSubs()**. In any task you're going to have objectives/states; we haven't dove deep on objectives yet, but you'll initialize these objectives in this function. Likewise, you'll want to link these objectives allowing you to transition between them. For example, in Start Gate SM, our two objectives are Search and Attack. The linking goes Search --> Attack --> task_success or task_aborted. This function is where you get to define your state transitions. The last method you must implement is initMapperSubs. This function is not always used, but it has practical use if certain pose information from the mapper will guide your state transitions. The task SM has the ability to abort objectives which can guide state transitions. 

All states in every task SM will inherit from Objective (task.py) which in turn inherits from smach.State. Just like the Task class, the Objective class provides many tools to the programmer. The most useful tool is the goToPose method. Most Objectives will want to send the sub to a goal pose. This method allows the programmer to send the sub to this pose simply by calling this method. Inheriting from the Objective class also gives the programmer the sub's pose at any time through the attribute self.curPose. 
