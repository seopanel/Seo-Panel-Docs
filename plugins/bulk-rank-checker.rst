.. title:: Bulk Keyword Rank Checker Plugin for SEO Panel | Multi-URL Position Tracker

.. meta::
   :description: Bulk Keyword Rank Checker plugin for SEO Panel tracks keyword rankings for multiple URLs and search engines simultaneously, with PDF/CSV/HTML reports, SERP viewer, graphical charts and email delivery.
   :keywords: bulk keyword rank checker, seo panel bulk rank checker, keyword position tracker, multi url rank checker, serp results viewer, seo panel rank reports


Bulk Keyword Rank Checker
~~~~~~~~~~~~~~~~~~~~~~~~~~

.. raw:: html

   <div style="background: linear-gradient(135deg, #1e3a5f 0%, #1a5276 50%, #1976d2 100%); border-radius: 10px; padding: 18px 24px; margin: 16px 0 28px 0; display: flex; align-items: center; justify-content: space-between; flex-wrap: wrap; gap: 14px; box-shadow: 0 4px 14px rgba(30,58,95,0.35);">
     <div style="display: flex; align-items: center; gap: 16px;">
       <div style="background: rgba(255,255,255,0.15); border-radius: 8px; width: 48px; height: 48px; display: flex; align-items: center; justify-content: center; flex-shrink: 0;">
         <i class="fas fa-chart-bar" style="color: #fff; font-size: 22px;"></i>
       </div>
       <div>
         <div style="display: flex; align-items: center; gap: 8px; margin-bottom: 4px;">
           <span style="color: #fff; font-size: 16px; font-weight: 700; line-height: 1;">Bulk Keyword Rank Checker Plugin</span>
           <span style="background: rgba(255,255,255,0.2); color: #fff; font-size: 11px; font-weight: 600; padding: 2px 8px; border-radius: 20px; line-height: 1.5;">v3.0.0</span>
         </div>
         <div style="color: rgba(255,255,255,0.82); font-size: 13px; line-height: 1.4;">Track rankings for <strong style="color:#fff;">multiple keywords &amp; URLs</strong> simultaneously — PDF, CSV &amp; HTML reports with SERP viewer.</div>
       </div>
     </div>
     <a href="https://www.seopanel.org/plugin/l/49/bulk-keyword-rank-checker/" target="_blank"
        style="display: inline-flex; align-items: center; gap: 8px; background: #fff; color: #1e3a5f; padding: 10px 22px; border-radius: 7px; font-weight: 700; font-size: 14px; text-decoration: none; box-shadow: 0 2px 8px rgba(0,0,0,0.18); white-space: nowrap; transition: opacity .2s;"
        onmouseover="this.style.opacity='.88'" onmouseout="this.style.opacity='1'">
       <i class="fas fa-download"></i> Download
     </a>
   </div>

Bulk Keyword Rank Checker tracks the search engine position of multiple keywords across multiple URLs and search engines simultaneously — within a single campaign. It generates detailed HTML, PDF and CSV reports, provides a SERP results popup viewer, supports graphical trend charts, and delivers reports via email on a schedule.

.. image:: ../_static/sp_brc_report_summary.png
   :alt: Bulk Keyword Rank Checker report summary showing keyword positions across multiple URLs

The plugin menu provides the following sections:

- **Report Summary** – Dashboard overview of all campaign ranking results
- **Campaign Manager** – Create and manage bulk rank checking campaigns
- **Detailed Position Reports** – Per-keyword, per-URL position history with filtering
- **Graphical Position Reports** – Visual ranking trend charts
- **Generate Reports** – Manually trigger report generation (admin, if enabled)
- **Cron Command** – Set up automated report generation (admin only)
- **Plugin Settings** – Configure access and cron behaviour (admin only)
- **User Type Settings** – Per-user-type keyword/website/search-engine limits (admin only)

~~~~~~~~~~~~~~
Report Summary
~~~~~~~~~~~~~~

Report Summary has three tabs - **Report Summary** (a Campaign Report grid, keyword by URL by search engine, each cell showing the current rank, its change since last check, and a trend-chart icon), **Keyword Overview Report** and **Page Overview Report** (the same data rolled up per keyword and per URL respectively).

.. image:: ../_static/sp_brc_serp_results.png
   :alt: Bulk Keyword Rank Checker SERP results popup over the Report Summary's ranking distribution breakdown

Click any result cell to open the **SERP Results** popup, which displays the actual top search results returned for that keyword on that search engine — useful for competitive analysis - and each tab also shows a Ranking Distribution breakdown (Top 3 / Page 1 / Page 2 / Lower / Not Ranked counts).

Filter by **Campaign**, **Period**, **Keyword** and **Search Engine**. Export options include **CSV**, **Print** and **Export PDF**.

~~~~~~~~~~~~~~~~
Campaign Manager
~~~~~~~~~~~~~~~~

Campaign Manager is where bulk rank checking campaigns are created. Each campaign defines the target website, language, country, search engines, keywords and URLs to track.

.. image:: ../_static/sp_brc_campaign_manager.png
   :alt: Bulk Keyword Rank Checker Campaign Manager listing campaigns with keyword/URL/search-engine counts and status

**Creating a New Campaign**

.. image:: ../_static/sp_brc_new_campaign.png
   :alt: Bulk Keyword Rank Checker New Campaign form with keywords, links, cron and email-delivery fields

1. Click **New Campaign**
2. Select the **Website**
3. Enter the campaign **Name**
4. Select the **Language**
5. Select the **Country**
6. Select one or more **Search Engines** (use Select All / Clear All to check or clear every active engine)
7. Paste the **Keywords** to track, one per line or comma-separated
8. Paste the **Links** (URLs) to check rankings for, one per line or comma-separated
9. Set **Execute with cron** to Yes to include this campaign in automated runs
10. Set the **Reports generation interval** (Daily, Weekly, etc.)
11. Set **Send reports** if you want completed reports emailed out on that interval, then enter one or more addresses under **Email**
12. Click **Proceed** to save

**Campaign Actions**

- **Run Campaign** – Start crawling ranks immediately for this campaign (only shown when **Enable reports generation from user interface** is on in Plugin Settings - otherwise campaigns only run via cron)
- **View Reports** – Jump to Report Summary, scoped to this campaign
- **Send reports** – Manually trigger the email delivery configured on the campaign (only shown when Send reports isn't set to "Not Send")
- **Activate / Inactivate** – Toggle campaign status
- **Edit** – Modify campaign settings
- **Delete** – Remove the campaign

~~~~~~~~~~~~
Run Campaign
~~~~~~~~~~~~

.. image:: ../_static/sp_brc_run_campaign.png
   :alt: Bulk Keyword Rank Checker Run Campaign progress view with a live crawl log

The Run Campaign view shows a progress bar as keywords are being crawled, displaying the number of crawled keywords vs. total, which keyword is currently running, and a live log of each keyword/search-engine result as it's saved (or skipped, if no results were returned). Once finished, results are available in the report views.

~~~~~~~~~~~~~~~~~~~~~~~~~
Detailed Position Reports
~~~~~~~~~~~~~~~~~~~~~~~~~

Detailed Position Reports shows one keyword's rank history over time for every URL in the campaign. Filter by **Campaign**, **Keyword**, **URL**, **Period** and **Search Engine**.

.. image:: ../_static/sp_brc_detailed_reports.png
   :alt: Bulk Keyword Rank Checker Detailed Position Reports with a day-by-day rank history

Results are grouped by date, with one row per URL showing its **Rank** for that day (colour-coded by position, with a green up/down arrow against the previous check, or a **Fail** badge if the crawl failed) and the actual URL that was **Link Found** on the SERP.

~~~~~~~~~~~~~~~~~~~~~~~~~~
Graphical Position Reports
~~~~~~~~~~~~~~~~~~~~~~~~~~

Graphical Position Reports renders a ranking trend line over time for a keyword/URL/search engine combination, using the same **Campaign**, **Keyword**, **URL**, **Period** and **Search Engine** filters as Detailed Position Reports. The Y axis runs inverted (0 at the top) so a rising line always means an improving rank - spot drops or improvements at a glance.

.. image:: ../_static/sp_brc_graphical_reports.png
   :alt: Bulk Keyword Rank Checker Graphical Position Reports trend line chart

~~~~~~~~~~~~~~~~
Generate Reports
~~~~~~~~~~~~~~~~

The Generate Reports section (admin only, if enabled via settings) lets you manually trigger report generation for a campaign directly from the user interface, without requiring cron access.

.. image:: ../_static/sp_brc_generate_reports.png
   :alt: Bulk Keyword Rank Checker Generate Reports form

~~~~~~~~~~~~
Cron Command
~~~~~~~~~~~~

The Cron Command section provides the server crontab command to automate report generation on a schedule. Access it via **Admin Panel → Bulk Keyword Rank Checker → Cron Command** for the pre-filled command with your installation path. The default schedule runs every 20 minutes:

.. code-block:: bash

   */20 * * * * php /path/to/seopanel/plugins/bulkrankchecker/cron.php

~~~~~~~~~~~~~~~
Plugin Settings
~~~~~~~~~~~~~~~

- **Allow user to access the campaign manager** – When enabled, non-admin users can create and manage campaigns and view reports
- **Number of keywords in cron job** – How many keywords are processed per cron execution (default: 1) - this row exists but is hidden in the Plugin Settings page itself; change it directly in the ``brc_settings`` table if needed
- **Enable reports generation from user interface** – When enabled, the Generate Reports menu item (and each campaign's **Run Campaign** action) is shown to admins

~~~~~~~~~~~~~~~~~~
User Type Settings
~~~~~~~~~~~~~~~~~~

User Type Settings (admin only) sets per-user-type limits for tiered/subscription access.

.. image:: ../_static/sp_brc_user_type_settings.png
   :alt: Bulk Keyword Rank Checker User Type Settings with keyword, website and search engine limits

- **Keywords Count** – Maximum keywords this user type can track across all their campaigns
- **Websites Count** – Maximum websites this user type can run campaigns for
- **Search engine count** – Maximum search engines this user type can select per campaign
- **Lowest report generation interval** – The shortest reporting interval this user type is allowed to set (e.g. 2 Days) - prevents lower tiers from scheduling overly-frequent reports
