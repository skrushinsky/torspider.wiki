## Concurrency

Network connections are slow. Whenever performance is important, the common remedy is to distribute the scope of work between _workers_ executing tasks _in parallel_. In asynchronous software design<sup>[1](#footnote-1)</sup> (which is just our case) workers run in the same system process. 

Default number of workers is **10**. Even my outdated laptop with 1.7Gib memory and AMD C-50 processor running Linux with moderate WiFi connection traverses 100 pages in about 3-5 minutes. Running 50-100 workers on
a contemporary MacBook gives much better results, but after several hours its WiFi adapter breaks down. So, consider your hardware and network capacity. This requires trial and error.

Also, tasks may be executed by a number of parallel **processes**. Here is example of starting 10 separate 
processes:

```
$ seq 10 | xargs -Iz -P10 torspider
```
Each process may include many workers. Of course, this is an extreme case!

## The Workflow

1. As soon as new URL is available, worker tries to get corresponding web page. 
1. Whatever is the result — success or failure, it is propagated to available consumers<sup>[2](#footnote-2)</sup> and recorded to inner Redis structures. 
1. Links are extracted and appended to the PENDING queue.

## Task States

"Task" is an URL to be visited. 

![Task States](https://github.com/skrushinsky/torspider/blob/master/doc/img/task_states.png)

Lifecycle of a task consists of 3 stages:

* **pending**: not taken by a worker
* **working**
* **failure** if worker failed to process the task, otherwise: **success**.

Technically, all of these states are represented by Redis sets. Additionally, the **pending** state is based on a list.


## Throttling

Sometimes pending tasks queues grows much faster then the set of completed tasks. This usually happens when the crawler is allowed to follow external links, so that each passed page adds a dozen of new URLs to be visited. One way to control the speed of tasks growth is method often called _throttling_.

After a page is successfully parsed, worker calculates ratio of completed tasks to pending ones:

```
ratio = completed / pending
```

If the result is less than **throttling_ratio** option<sup>[3](#footnote-3)</sup>, which means that there are too many pending tassks, the worker instead of adding new tasks, takes the next task from the queue. 


- - -

## Footnotes

**<a name="footnote-1">1</a>**: Alternatives to _asynchronous_ multitasking are _multi-threading_ and _multi-processing_. Asynchronous design is considered the most efficient, provided that there are no _blocking_ procedures. 

**<a name="footnote-2">2</a>**: see [Extending](/skrushinsky/torspider/wiki/Extending)

**<a name="footnote-3">3</a>**: see [Options](/skrushinsky/torspider/wiki/Options)