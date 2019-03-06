# State Machine Documentation
## Brief
There are two levels of state machines (SM): **mission level** and **task level**. The mission level SM controls transitions between different task SMs, pictured in red. Each task respectively is its own SM. That is to say, the mission SM's states are SMs themselves, but the task SMs' states, pictured in green, are just states. mission_config/config/mission_config.yaml is used to configure both levels of SMs. The mission level SM is configurable via the mission_tasks and task/<task>/failed_repeat parameters. The task SMs are configurable under the task/<task>/ parameters. 

![image](State_Machine.png)

## Launching
```
roslaunch state_machine state_machine.launch
```
## Structure & Functionality
Let's add some nomenclature: the red cylinders in the above image are called **tasks**. The green circles are called **objectives** (objtv). That is to say the mission SM's states are tasks, and the tasks' states are objectives. 99% of the logic of what the sub does is in the green objectives.

Let's start at the beginning of the above image. The mission SM first starts with the Start Gate task. Start Gate's first objective is Search. So, the search objective is the first piece of code to run and have control over the sub. After it completes, the Start Gate SM will execute the Attack objective. Depending on if the Attack objtv returns "task_success" or "task_failure" the mission SM will transfer control to the first objtv in the Dice SM or back to the Search objtv b/c of the failed_repeat is true in the image. 

So continues the state machine. Not very important, but the last task's return value will determine the overall output of the mission SM. This output has no practical value, however, since we have cycled through all of our states and completed the mission.

## Configuration
In mission_config/config/mission_config.yaml the state machine can be configured via the _mission_tasks_ and _tasks_ parameters.
First, the **mission_tasks** parameter tells the sub which tasks to do. Even if a task is listed in the tasks parameter, if it's not listed in mission_tasks, it will not be exectued. This allows the programmer to easily turn on and off tasks. 

Second, inside the **tasks** parameter each task is listed along with the tags _prior, search_alg, failed_repeat, and object_localizers_. The **prior** is the [x,y,z] coordinate of where we initially think the task is located. If the task implements the search objective, it will go to the prior first. The **search_alg** is a string of the search algorithm the search objective should use. Currently, only "simple" is allowed. Each task can exit in one of two ways: _task_success_ or _task_aborted_. In the case of **task_success** we simply transition to the next task. The **failed_repeat** indicates the response the task should take to a **task_aborted**. If true, the mission SM will <u>attempt the task again</u> until we get a task_success response and transition. Additionally, other parameters unique to a particular task can be placed here. The **object_localizers** tag in each task is used by the localizer. See the localizer documentation for more info. See the following example:

mission_config.yaml:
<pre>
<b>tasks:
 start_gate:
  prior: [4,-1,-1.5]
  search_alg: simple
  dist_behind_gate: 1.0 </b> # tag unique to start_gate
  <b>failed_repeat: true   </b>
  object_localizers:
    start_gate_pole: ['gate_pnp_color', 'gate_midpoint']
 <b>dice:
  prior: [1,1,-1]
  search_alg: simple
  failed_repeat: false </b>
  object_localizers:
    dice1: dice_box
    dice2: dice_box
    dice5: dice_box
    dice6: dice_box
<b>mission_tasks: </b># Tasks To Do In Order
 <b>- start_gate </b>
</pre>

## Writing Your Own Task
Note for the reader, this structure may seem complex at first, but remember this structure is designed to ultimately aid the programmer! Stick with learning it, and you'll have a lot of great tools at your disposal. Tasks inherit from the abstract class, **Task** in task.py, which in turns inherits from <u>smach.StateMachine</u>. This ultimate inheritance from smach.StateMachine gives tasks their SM attributes. The extra layer of inheriting from an abstract class Task instead of directly inheriting from smach.StateMachine is purely to <u>guide the programmer's</u> writing of a task as discussed below. 

The abstract class Task requires the programmer to implement 3 methods: **initObjectives()**, **linkObjectives()** and **initMapperSubs()**. In any task you're going to have objectives/states; we talk about objectives below, think about them as states inside a task. You'll initialize them in this function. Likewise, you'll want to link these objectives allowing you to transition between them. For example, in Start Gate SM, our two objectives are Search and Attack. The linking goes Search --> Attack --> task_success or task_aborted. linkObjectives() is where you get to define your state transitions. The last method you must implement is initMapperSubs(). This function is not always used, but it has practical use if certain pose information from the mapper will guide your state transitions. For example, we should stop the Search objtv and transition to Attack if we've found the gate.

All states in every task SM will inherit from Objective (in task.py) which in turn inherits from smach.State. The Objective class provides useful tools to the programmer. The most useful tool is the **goToPose()** method. Most Objectives will want to send the sub to a goal pose. This method allows the programmer to send the sub to this pose simply by calling this method. Inheriting from the Objective class also gives the programmer the sub's pose at any time through the attribute **self.curPose**. 

An important note on linking objtvs: Our state machine framework, smach, allows sophisticated state transitions. As you can see in the above image, the mission SM only has 2 types of transitions between its states: task_success and task_aborted. Whereas in the task SMs, you can define your own transition. Reference the linkObjectives() method of any task we've completed to see its transitions. To find out more info about smach, please reference the [smach documentation](http://wiki.ros.org/smach/Documentation. 