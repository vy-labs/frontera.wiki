#### Entry points: 
Frontera is plugged into scrapy through settings
`scheduler`: 'frontera.contrib.scrapy.schedulers.frontier.FronteraScheduler'
```
SPIDER_MIDDLEWARES.update({
 'frontera.contrib.scrapy.middlewares.schedulers.SchedulerSpiderMiddleware': 1000,
})
DOWNLOADER_MIDDLEWARES.update({
   'frontera.contrib.scrapy.middlewares.schedulers.SchedulerDownloaderMiddleware': 1000,
})
```
### Notes on FronteraScheduler
1. public methods used by scrapy: `enqueue_request` and `next_request`
a. `enqueue_request`: used for seeding. Seeds are set in meta by vy_crawler through base spider.
b. next_request: Scheduler calls next_request on timely basis to fetch new requests from backend(sqlalchemy backend in our case)
c. `SchedulerSpiderMiddleware` calls `process_exception` when it catches exceptions from spider.
d. `SchedulerDownloaderMiddleware` calls `process_spider_output` for processing  downloaded request(mark crawled, extract new links)

