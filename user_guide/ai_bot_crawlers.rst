.. title:: AI Bot Crawlers | Track GPTBot, ClaudeBot & PerplexityBot Visits

.. meta::
   :description: Track GPTBot, ClaudeBot, PerplexityBot and other AI crawlers visiting your site, with reverse-DNS verification and a breakdown of top crawled pages.


AI Bot Crawlers
~~~~~~~~~~~~~~~~

Tracks actual AI crawler bots - GPTBot, ClaudeBot, PerplexityBot and others - visiting your site to read and index it. Since bots don't run JavaScript, this is measured separately from the AI Referral Report's click-through traffic.

1) Go to **Seo Tools => AI Visibility => AI Bot Crawlers**

2) Pick a **Website** and **Period**, then click **Show Records**

   .. image:: ../_static/sp_ai_bot_crawlers.png

   - Needs the bot collector script from :doc:`ai_setup` installed first
   - **Verified** means the crawler's IP passed a reverse-DNS check on your own server at the moment it visited - the same method used to confirm Googlebot. Treat it as advisory analytics, not forensic proof
   - **Platform breakdown** and **Top crawled pages** tables are included below the summary
