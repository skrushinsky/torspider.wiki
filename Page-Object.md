Page is an object, passed to consumer functions. Contains properties of successfully loaded web page.

## Available properties

* **url**: the task (in case of redirects may differ from **response.effective_url**)
* **response**: tornado.httpclient.HTTPResponse object
* **soup**: [BeautifulSoup](https://www.crummy.com/software/BeautifulSoup/bs4/doc/) object
* **base**: base address of the page
* **title**: page title
* **meta**: dictionary of meta-tags
* **text**: page content as plain text
* **language**: content language (two-letter code)
* **links**: dictionary of inner and outer links from the page:<br>
             `{'inner': [...], `outer`: [...] }`
* **language**: content language (two-letter code)
* **headers**: important HTTP response headers

NOTE: most of the properties are initialized lazily. E.g., if **language** will not be detected
until you read **page.language** property.

## Useful methods

* **as_dict()**: returns dictionary, containing all page attributes, which maty be futher serialized.