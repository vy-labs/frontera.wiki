plugged in through frontera setting `BACKEND = frontera.contrib.backends.sqlalchemy.FIFO`

`add_seeds`: called only for seed requests during start of crawling. Requests are marked not crawled and stored in db.

`get_next_request`:  called by scheduler on timely basis for fetching new requests. requests are marked as Queued and returned to the scrapy engine.

`page_crawled`: marks requests as crawled in db.

`page_error`: spider or download middleware errors are caught and added here. Requests are marked as errored.

`links_extracted`: inserts extra links fetched and marks them as not crawled.