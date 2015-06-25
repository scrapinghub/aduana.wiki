# Revisiting web pages
I found this very interesting answer in Stack Overflow about revisiting crawlers:

http://stackoverflow.com/questions/10331738/strategy-for-how-to-crawl-index-frequently-updated-webpages

The first link I already knew when designing this: 
http://crawl-frontier.readthedocs.org/en/opic/topics/scheduler-optimal.html

The main problem with that formulation is that you need to solve an optimization problem, although a convex one, and so some approximation (clustering similar pages) was made. Maybe if we code it in C it will be more efficient and could scale to billions of pages as has happened with PageRank/HITS.

The second link about page change estimation I didn't know about. It seems it arrives at the same estimator I got here although following a different process:
http://crawl-frontier.readthedocs.org/en/opic/topics/scheduler-optimal.html#estimation-of-page-change-rate

I should read the paper nevertheless because it gives a way deeper study of the estimator.

It seems that other crawlers use way simpler approaches, where the wait time between refreshes just get adjusted if the page has changed:
- Nutch: http://www.quora.com/Does-nutch-support-revisit-and-selection-policy-of-a-typical-web-crawler
- Heritrix: See section 6.1.2.4. AdaptiveRevisitingFrontie at 
            http://crawler.archive.org/articles/user_manual/config.html#frontier

