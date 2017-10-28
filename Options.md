## Rules

You may define options in local.conf file or via command-line arguments.

* Options from **local.conf** override those from  **default.conf**.
* Options from command line override those from both the configuration files.

Please, note: when defining options via command-line, you have to substitute underscores with hyphens, e.g.: 
* `connect_timeout --> connect-timeout`

## Available options

| **name**           | **type** | **description**                          | **default**      |
|--------------------|----------|------------------------------------------|------------------|
| **proxy**              | str      | HTTP proxy                               | 'localhost:8118' |
| **connect_timeout**    | float    | connect timeout in seconds               | 10.0             |
| **request_timeout**    | float    | request timeout in seconds               | 20.0             |
| **validate_cert**      | bool     | should we validate SSL certificate?      | False            |
| **max_pages**          | int      | Maximum pages to traverse                | 100              |
| **clear_tasks**        | bool     | Clear existing data                      | False            |
| **workers**            | int      | Number of asynchronous workers           | 10               |
| **follow_outer_links** | bool     | Should we follow links to other sites?   | True             |
| **follow_inner_links** | bool     | Should we traverse the same site?        | True             |
| **throttling_ratio**   | float    | minimal completed to pending tasks ratio | 0.9              |
