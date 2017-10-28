## The Workflow

As soon as new URL is available, worker tries to get corresponding web page. Whatever is the result — success or failure, it is propagated to available consumers<sup>[1](#footnote-1)</sup> and recorded to inner Redis structures. Next, links are extracted and appended to the PENDING queue.

## Task States

"Task" is an URL to be visited. 

![Task States](https://github.com/skrushinsky/torspider/blob/master/doc/img/task_states.png)

Lifecycle of a task consists of 3 stages:

* **pending**: not taken by a worker
* **working**
* **failure** if worker failed to process the task, otherwise: **success**.

Technically, all of these states are represented by Redis sets. Additionally, the **pending** state is based on a list.

- - -
**<a name="footnote-1">1</a>**: see [Extending](/skrushinsky/torspider/wiki/Extending)