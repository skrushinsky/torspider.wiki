By "task" I mean an URL to be visited. 



Lifecycle of a task consists of 3 stages:

* **pending**: not taken by a worker
* **working**
* **failure** if worker failed to process the task, otherwise: **success**.