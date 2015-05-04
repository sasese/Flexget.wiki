Two Plugins is a project to create entries by scraping index pages provided by standard input plugins [(Parse URLs)](https://github.com/sasese/Flexget/blob/sasese_development/flexget/plugins/input/parse_urls.py), and (Cleanup Input) disassemble and reassemble entries with higher fidelity by comparing and combining titles, meta info and URLs.

Tips and Links for Parse URLs:
* On caching:
 1. [Trakt List input plugin, @cached interval](https://github.com/Flexget/Flexget/blob/develop/flexget/plugins/input/trakt_list.py#L82)
 2. [RSS input plugin, all_entries](https://github.com/sasese/Flexget/blob/develop/flexget/plugins/input/rss.py#L256)
* On comparing collections:
 1. [Sets and frozensets](http://python.about.com/od/pythonstandardlibrary/a/set_types.htm)
 2. [Dictionaries and lists](http://www.gossamer-threads.com/lists/python/python/1122653#1122653)
 3. [Mixed types](http://stackoverflow.com/questions/642763/python-intersection-of-two-lists)
 4. [Lists; Speed and preserving order](http://stackoverflow.com/questions/3462143/get-difference-between-two-lists)
 5. [Collection types](https://docs.python.org/dev/library/collections.html)

Resources for Parse URLs:
* [URL RegEx (MIT)](https://gist.github.com/dperini/729294)
* [BeautifulSoup](http://www.crummy.com/software/BeautifulSoup/bs4/doc/)
* [FlexGet's HTML input plugin](https://github.com/sasese/Flexget/blob/develop/flexget/plugins/input/html.py)
* [lxml (BSD, MIT)](http://lxml.de/)
* [Scrapy](https://scrapy.readthedocs.org/en/latest/intro/overview.html)