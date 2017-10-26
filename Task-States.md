By "task" I mean an URL to be visited. 

![Task States](https://github.com/skrushinsky/torspider/blob/master/doc/img/task_states.png)

Lifecycle of a task consists of 3 stages:

* **pending**: not taken by a worker
* **working**
* **failure** if worker failed to process the task, otherwise: **success**.

Technically, all of these states are represented by Redis sets. Additionally, the **pending** state is based on a list.