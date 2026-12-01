.. title:: AI Setup | Install AI Tracking & Bot-Collector Scripts

.. meta::
   :description: One-time setup for Seo Panel's AI Visibility suite - install the AI tracking snippet and bot-collector script, plus optional robots.txt AI crawler rules and an llms.txt generator.


AI Setup
~~~~~~~~

The one-time installation hub for the whole AI Visibility suite - install this first, since the AI Referral Report and AI Bot Crawlers pages both start out empty until their matching piece here is in place.

1) Go to **Seo Tools => AI Visibility => AI Setup**, pick a **Website**

2) On the **Setup** tab, copy the **tracking snippet** and paste it into your site's template (before ``</head>`` or ``</body>``) - this is what feeds the **AI Referral Report**

3) Copy the **bot-collector script URL** and have your site request it on every page load (a simple include works) - this is what feeds **AI Bot Crawlers**, since bots don't execute the JS snippet

   .. image:: ../_static/sp_ai_setup.png

   - The tracking snippet stores no cookies, no localStorage and no visitor identifiers - only that a visit arrived from a given AI platform to a given page
   - If the website is a WordPress site SEO Panel can reach directly, it offers a one-click, zero-touch install of both pieces instead

4) Switch to the **Advanced** tab for everything else - all of it optional, and only usable once an admin has configured a writable **Document Root Path** (and, for the access-log-based checks, an **Access Log Path**) for this website under **Server Access Configuration**

   .. image:: ../_static/sp_ai_setup_advanced.png

   - **AI Crawler Rules** toggles a Disallow rule per AI platform (ChatGPT, Claude, Perplexity, Google-Extended and others) inside a clearly marked block in the site's live ``robots.txt`` - everything else in the file is left untouched, and every change is recorded to an exportable audit trail
   - **Regenerate llms.txt** builds an ``llms.txt`` file from data Seo Panel already has (title, description, crawled pages) - it refuses to overwrite a hand-authored one unless you confirm
   - **AI-Bot Response Headers** adds an ``X-Robots-Tag`` header for selected file types via a managed block in the site's ``.htaccess`` - every save is verified live against the site before it's kept, and automatically reverted if it would make the site unreachable
