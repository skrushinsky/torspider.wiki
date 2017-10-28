Network connections are slow. Whenever performance is important, the common remedy is: to distribute the scope of work between _workers_ executing tasks _in parallel_. In asynchronous software design<sup>[1](#footnote-1)</sup> (which is our case) workers run in the same system process. 

Default number of workers is **10**. Even my outdated laptop with 1.7Gib memory and AMD C-50 processor running Linux with moderate WiFi connection traverses 100 pages in about 3-5 minutes. Running 50-100 workers on
a contemporary MacBook gives much better results, but after several hours its WiFi adapter breaks down. So, consider your hardware and network capacity. This requires trial and error.

Also, tasks may be executed by a number of parallel **processes**. Here is example of starting 10 separate 
processes:

```
$ seq 10 | xargs -Iz -P10 torspider
```
Each process may include many workers. Of course, this is an extreme case!

- - -

## Footnotes

**<a name="footnote-1">1</a>**: Alternatives to _asynchronous_ multitasking are _multi-threading_ and _multi-processing_. Asynchronous design is considered the most efficient, provided that there are no _blocking_ procedures. 