.. title:: Manage AI Platforms | AI Crawler & Referral Source Catalog

.. meta::
   :description: Admin-only catalog of every AI platform Seo Panel recognizes - hostnames, bot user-agent patterns and robots.txt tokens for ChatGPT, Perplexity, Google-Extended and more.


Manage AI Platforms
~~~~~~~~~~~~~~~~~~~~

New in Seo Panel 7.0.0, admin-only. The catalog every other AI Visibility tool matches against - hostnames, bot user-agent patterns and robots.txt tokens for ChatGPT, Perplexity, Google-Extended and the rest. This is what actually drives the matching behind :doc:`ai_referral_report` and :doc:`ai_bot_crawlers`, and what populates the per-platform toggle list on :doc:`ai_setup`'s robots.txt rules.

1) Go to **Seo Tools => AI Visibility => Manage AI Platforms** (admin only)

   .. image:: ../_static/sp_aiv_manage_platforms_crop.png

   - **Active** - Whether this platform is matched at all, for bot classification on **AI Bot Crawlers**
   - **Referral Source** - Whether click-through traffic from this hostname counts as an AI referral on **AI Referral Report**. Keep this **off** for a vendor domain used only for bot matching (*Eg:* ``google.com`` for Google-Extended) - otherwise that domain's ordinary traffic gets mis-counted as AI referrals
   - **Edit** / **Delete** an existing row, or use **Add Platform** below the table for one not already listed

2) **Add Platform** to track a new AI crawler or referral source Seo Panel doesn't already recognize

   .. image:: ../_static/sp_aiv_manage_platforms_addform.png

   - **Platform code** - A short internal key, *Eg:* ``chatgpt``
   - **Hostname** - The domain to match, *Eg:* ``chat.openai.com``
   - **Display name** - Shown throughout the AI Visibility reports, *Eg:* ``ChatGPT``
   - **Bot UA pattern** - The substring to match in the crawler's User-Agent header for bot detection, *Eg:* ``GPTBot``
   - **Robots.txt User-agent token** - Optional. The exact token this crawler documents for its own ``robots.txt`` ``User-agent:`` line, *Eg:* ``Google-Extended``. Leave blank to reuse the Bot UA pattern above
   - **Verify suffix** - Optional. The hostname suffix used for the reverse-DNS verification check shown as **Verified** on AI Bot Crawlers
