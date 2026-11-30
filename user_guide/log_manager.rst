.. title:: Log Manager | Crawl Log, Proxy Log & Mail Log

.. meta::
   :description: Review every crawl request, proxy check, and sent email in one place with Seo Panel's Crawl Log Manager, Proxy Log Manager, and Mail Log Manager.



Logs Manager
~~~~~~~~~~~~~~~~~~

~~~~~~~~~~~~~~~~~~
Crawl Log Manager
~~~~~~~~~~~~~~~~~~

In this section we will manage all crawl logs of the system.

1) Go to **Admin Panel => Logs Manager => Crawl Log Manager**

2) Check details in following screen shot

   .. image:: ../_static/sp_crawl_log1.png
   
   **Search Filters**

   - **Search** - Enter a string to do common search through most of the log fields. `Eg:` website name or keyword name 

   - **Period** - Enter date interval to filter the logs

   - **Status** - Select status of log to filter[Success / Fail]

   - **Report Type** - Filter to one log source: **backlink**, **backlink_detail**, **other**, **review**, **saturation** or **usage_data**

   - **Search Engine** - Select particular search engine to filter the logs
   
   - **Proxy** - Select particular proxy to filter the logs
   
   
   **Display Columns**

   - **Reference** - The object crawled in seo panel. `Eg:` website url, keyword name etc

   - **Subject** - The object crawled through which subject `Eg:` search engine name
   
   - **Details** - The details of the crawl log and it help us to find the root cause of errors
   
   - **Action** - Using it we can delete a particular log. Using bottom 'Delete' button we can delete 
   
   
   Using bottom 'Clear All Logs' button, we can delete all logs in the system.
    
   `Note:` Also **daily cron job** will **delete all logs before 3 months**. 
   
   
3) **Click on 'Id'** in logs reports will show more detailed report of a crawl log, with details like cookie, Referer, Post Fields, User agent etc


~~~~~~~~~~~~~~~~
Mail Log Manager
~~~~~~~~~~~~~~~~

Tracks every email Seo Panel has sent - report emails, alerts, password resets and more - along with whether it succeeded.

1) Go to **Admin Panel => Logs Manager => Mail Log Manager**

   .. image:: ../_static/sp_mail_log1.png

   - Filter by **Search** (recipient/subject), **Period** and **Status**
   - Same **Delete** / **Clear All Logs** actions as Crawl Log Manager, and the same 3-month automatic cleanup
