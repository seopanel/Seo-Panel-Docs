.. title:: Scheduled SEO Reports | Slack/Discord Alerts & White-Label Client Reports

.. meta::
   :description: Schedule automated keyword and website SEO reports, get instant Slack/Discord webhook alerts on rank changes and critical issues, and set up a cron job with Seo Panel's Reports Manager.


Reports Management
~~~~~~~~~~~~~~~~~~~~~

~~~~~~~~~~~~~~~
Report Settings
~~~~~~~~~~~~~~~

Next step is to configure seo panel reports. This page moved under **System Settings** - it's no longer in the Reports Manager menu.

1) Go to **Admin Panel => System Settings => Global Reports Settings**

2) Enter details as following screen shot

   .. image:: ../_static/sp_report_settings.png

   - **Delay between each spider crawl(seconds)** - The delay between each crawling in your seo panel(Default value is `5 seconds`)

   - **Allow user to generate reports** - Allow users to generate reports or not(Default value is `No`)

   - **User agent** - User agent used while crawling a page in seo panel

   - **Allow users to schedule report** - Allow users to edit their report generation settings(Default value is `Yes`)

   - **Minimum Allowed Reporting Interval** - The shortest interval a user can schedule their own reports at - Daily, 2 Days, Weekly or Monthly (Default value is `Daily`)

   - **Allow use of email notifications for reports** - Enable this feature to send reports in email

   - **Send custom header with curl request** - Identify Seo Panel's own crawl requests with a custom HTTP header, rather than looking like a generic request

   - **AI Overview reference retention (days)** / **AI Overview rolling window (observations)** / **AI Overview data considered stale after (days)** / **AI Overview subdomain match policy** - New in Seo Panel 7.0.0. Tuning for how long **AI SERP Overview** (see :doc:`keyword`) keeps citation history, how many recent checks it rolls up, when it treats a cached result as too old to trust, and whether ``m.example.com`` counts as the same site as ``example.com`` (``registrable``) or must match exactly (``exact``) when matching citations. Leave these at their defaults unless you have a specific reason to change them

   - **Enable AI Insights email notification** / **Enable AI Visibility email notification** / **Enable AI Perception email notification** - New in Seo Panel 7.0.0. Master switches for the corresponding digest emails - see **Schedule Reports** below for the per-user toggles these gate

   - **Job queue finished-row retention (days)** / **Cron run log retention (days)** / **Cron job timing retention (days)** - New in Seo Panel 7.0.0. How long completed background-job rows, cron run history and cron timing data are kept before cleanup - see :doc:`scheduler_health`

.. _report-cron-command:

~~~~~~~~~~~~
Cron Command
~~~~~~~~~~~~

Cron job is the best method to generate reports effectively with out failures. 

1) Go to **Admin Panel => Reports Manager => Cron Command**

2) Add following command to your cron tab - this page now shows the exact path for your own install and copies to clipboard, and also lists the other cron jobs Seo Panel can use (Site Auditor, Proxy Checker, Directory Submission), each with its own schedule and script path

   .. code-block:: bash

      */15 * * * * php /var/www/html/sp/cron.php

   .. image:: ../_static/sp_report_cronjob.png


   Check following tutorials to setup cron job in different environments
   
   **Setup cron job in cpanel**  
   
   https://www.siteground.com/tutorials/cpanel/cron_jobs.htm 
 
   .. raw:: html

	  <div class="embed-responsive embed-responsive-16by9">
      	<iframe class="embed-responsive-item" src="https://www.youtube.com/embed/bmBjg1nD5yA" frameborder="0" allowfullscreen></iframe>
   	  </div>
   
   **Setup cron job in plesk**    
    
   .. raw:: html

	  <div class="embed-responsive embed-responsive-16by9">
      	<iframe class="embed-responsive-item" src="https://www.youtube.com/embed/t0P4E6guKwU" frameborder="0" allowfullscreen></iframe>
   	  </div>
   
   **Setup cron job in linux**    
    
   .. raw:: html

	  <div class="embed-responsive embed-responsive-16by9">
      	<iframe class="embed-responsive-item" src="https://www.youtube.com/embed/UlVqobmcPuM" frameborder="0" allowfullscreen></iframe>
   	  </div>
   
   **Setup cron job in windows**    
    
   .. raw:: html

	  <div class="embed-responsive embed-responsive-16by9">
      	<iframe class="embed-responsive-item" src="https://www.youtube.com/embed/sx4vh4KdFPw" frameborder="0" allowfullscreen></iframe>
	  </div>
     
~~~~~~~~~~~~~~~~
Schedule Reports
~~~~~~~~~~~~~~~~

You can also schedule reports for different users

1) Go to **Admin Panel => Reports Manager => Schedule Reports**

2) Enter details as following screen shot

   .. image:: ../_static/sp_report_schedule.png

   - **User** - Select corresponding user to schedule reports  

   - **Next report generation time** - Next report generation date

   - **Reports generation interval** - User report generation interval. We can set it as Daily, 2 days, Weekly and Monthly(Default value is `Daily`) 

   - **Email notification** - Enable this feature to send reports in user email

   - **AI Insights email notification** - New in Seo Panel 7.0.0. Enables a weekly digest of this user's new **AI Insights** recommendations, and - new in 7.0.0 - adds an AI Insights summary block to this scheduled report email too

   - **AI Visibility email notification** - New in Seo Panel 7.0.0. Enables a weekly **AI Visibility** digest (AI referrals, AI bot crawls, AI Overview citations) for this user's websites, and adds an AI Visibility Score/component/AI Referral ROI block to this scheduled report email too

      .. image:: ../_static/sp_report_schedule_aidigest.png

      Both digests are sent by the same cron job as your other scheduled reports - see :ref:`Cron Command <report-cron-command>` below. Nothing extra to set up beyond the cron job itself

   - **AI Perception email notification** - New in Seo Panel 7.0.0. Enables a digest of this user's **AI Perception Check** scheduled-tracking results (see :doc:`ai_perception_check`)

   - **Webhook URL** / **Platform** - New in Seo Panel 7.0.0. Sends a short summary, with a link back to Seo Panel, to this URL every time any email notification above would be sent - **Slack**, **Discord** or **Generic / Custom (JSON)**. Leave the URL blank to disable. **Send Test Notification** sends a sample payload immediately, so you can confirm the webhook URL works before relying on it

   - **Alert on rank changes** / **Position threshold** - New in Seo Panel 7.0.0. Sends an immediate webhook alert whenever one of this user's keywords moves by at least the given number of positions, or enters/drops out of the ranked results - in addition to, not instead of, the scheduled report above

   - **Alert on competitor rank changes** - New in Seo Panel 7.0.0. Same immediate alert, but for a tracked AI Perception Check competitor's rank movement instead of the user's own keyword

   - **Alert on new critical issues** - New in Seo Panel 7.0.0. Sends an immediate webhook alert when Site Auditor finds a page newly broken, deindexed, not mobile-friendly, not secure, or blocked by robots.txt

   
~~~~~~~~~~~~~~~~~~~~~~~~~
Report Generation Manager
~~~~~~~~~~~~~~~~~~~~~~~~~

We **did not recommend** to use this feature, as it may add captcha to search engine results. We plan to **deprecate** this feature in new releases. 

1) Go to **Admin Panel => Reports Manager => Report Generation Manager**

2) Enter details as following screen shot

   .. image:: ../_static/sp_report_generation.png

   - **Website** - Select the required website for report generation 

   - **Seo Tools** - Choose required seo tool from the list


~~~~~~~~~~~~~~~~~~~~~~~
Report Generation Logs
~~~~~~~~~~~~~~~~~~~~~~~

New in Seo Panel 7.0.0, admin-only. A day-by-day grid of whether each user's scheduled report actually ran, so you can spot a stuck or failing cron job without digging through raw logs.

1) Go to **Admin Panel => Reports Manager => Report Generation Logs**

   .. image:: ../_static/sp_report_generation_logs.png

   - Filter by **Period** and **User**
   - One column per day in the range, **Yes**/**No** per user - a run of **No** usually means the cron job (see **Cron Command** above) isn't running on schedule


~~~~~~~~~~~~~~~~
Archived Reports
~~~~~~~~~~~~~~~~

Here you can see overall reports of websites added in seo panel.
 

1) Go to **Admin Panel => Reports Manager => Archived Reports**

2) Enter search filter value according to your requirements.

   .. image:: ../_static/sp_report_archived.png
   
   **Filters**

   - **Name** - Enter required keyword filter the reports

   - **Period** - Enter date interval to filter the reports

   - **Website** - Choose required website to filter the results

   - **Report Type** - Leave blank to show every section below at once (as in the screenshot), or pick one to narrow the page to just that section:

      - **Keyword Position Summary** / **Website Statistics** - the original two report types
      - **Website Search Summary** / **Sitemap Reports Summary** - Search Console clicks/impressions/CTR/position, and sitemap submission status - see :doc:`webmaster-tools`
      - **Keyword Search Summary** - per-keyword Search Console performance
      - **Social Media Report Summary** - see :doc:`social-media-checker`
      - **Website Analytics Summary** - Google Analytics traffic - see :doc:`website-analytics`
      - **Review Report Summary** - see :doc:`review`

   Website/Keyword Search and Sitemap data reflects up to 2 days ago, and Website Analytics up to 1 day ago (reporting lag at the data source) - every other section reflects the exact period selected


3) You can also choose following to download and print reports in different formats

   - **PDF** - Click on `PDF icon` to download reports in PDF format
   
   - **Export** - Click on `Export Icon` to download reports in `.csv` format
   
   - **Print** - Click on `Print Icon` to print te reports