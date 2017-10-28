The program is *pluggable*. Briefly speaking, its primary responsibility is to traverse the network following a set of rules. **How to use the results** is entirely up to plugins. In one scenario each page must be parsed and saved to a database. Another scenario may require extracting from the page some special information, such as stock prices.

## Entry points

Pluggability is based on [setuptools](https://setuptools.readthedocs.io/en/latest/) **entry points**. Please, see **setup.py** file.

```
entry_points = {
    ...
    'torspider_init': [],
    'torspider_consume': [],
    'torspider_done': [],
}
```

An external Python application may declare in its **setup.py** the same entry points and register functions that implement some business logging. For instance, **torspider-mongo** plugin saves report to [MongoDB (https://docs.mongodb.com/manual/). It has following lines in its setup:

```
entry_points = {
    # see: http://amir.rachum.com/blog/2017/07/28/python-entry-points/
    'torspider_init': [
        'mongo_client_init = torspidermongo:init_client',
    ],
    'torspider_consume': [
        'mongo_client_save = torspidermongo:save_report',
    ],
})
```

The entry points are kind of hooks. Currently, the application supports the
following entry points.

#### torspider_init

Initialization. Any configuration steps required by the plugin. such as Connecting
to a database, should be done here. The application calls this before starting workers.

#### torspider_consume

Called by the workers after successfull or unsuccessfull request. The handler
function will be called with a dictionary, consisting of:

* **url** : absolute URL-address of the task
* **error** : error message<sup>[1](#footnote-1)</sup>
* **page** : [Page Object](/skrushinsky/torspider/wiki/Page-Object) that may be queried for
             misc. page attributes: title, text, meta-tags, language etc.<sup>[2](#footnote-2)</sup>

#### torspider_done

Callback for any clean-up actions.

- - -
In future the list of extension points will probably grow.


See:

* http://amir.rachum.com/blog/2017/07/28/python-entry-points/
* https://packaging.python.org/guides/creating-and-discovering-plugins/

- - -

## Footnotes

**<a name="footnote-1">1</a>**: The field is present only if the request has failed.

**<a name="footnote-2">2</a>**: The field is present only if the request succeeded; 