.. title:: Backlink Checker | Backlink Count, Referring Domains & Broken Link Detection

.. meta::
   :description: Check a website's backlink count and referring domains with a free Quick Backlink Checker, track changes over time with scheduled Backlink Reports, and find broken/lost backlinks with a per-link Backlink Details report.


Backlinks Checker
~~~~~~~~~~~~~~~~~

~~~~~~~~~~~~~~~~~~~~~~~
Quick Backlinks Checker
~~~~~~~~~~~~~~~~~~~~~~~

This feature used to find the **backlink of a website** by **with out storing any data** in database. Needs a Moz API token configured first - see **Admin Panel => System Settings => MOZ Settings**.


1) Go to **Seo Tools => Backlinks Checker => Quick Backlinks Checker**

2) Enter details as following screen shot

   .. image:: ../_static/sp_backlink_quick_checker.png

   - **Website** - Add website links one per line needs to be checked (up to 10 in demo mode)

3) **Click on 'Proceed'** to check the Moz backlink count for each - external pages linking to it, and to its root domain


~~~~~~~~~~~~~~~~~
Backlinks Reports
~~~~~~~~~~~~~~~~~

This section will show the backlink reports of websites

1) Go to **Seo Tools => Backlinks Checker => Backlink Reports**

2) Enter search filter details as following screen shot

   .. image:: ../_static/sp_backlink_report.png

  Shows saved Moz backlink counts (external pages to this page, and to the root domain) over the chosen period, with change indicators versus the previous entry.

New in Seo Panel 7.0.0: when **Enable DataForSEO for Backlink Checker** is turned on under **Settings => DataForSEO Settings** (see :doc:`dataforseo_settings`), rows measured via DataForSEO instead show total backlinks and referring domains (not quite the same page-count metric Moz used) plus an extra **Broken Backlinks** count - a dead-link check Moz doesn't provide. Rows already measured via Moz are unaffected either way.

   .. image:: ../_static/sp_backlink_report_broken.png


~~~~~~~~~~~~~~~~
Backlink Details
~~~~~~~~~~~~~~~~

New in Seo Panel 7.0.0. A paginated, per-link breakdown for one website - every individual backlink DataForSEO has found, filterable to just **Live** or **Lost** links. Needs **Enable DataForSEO for Backlink Checker** turned on (same setting as above) - this report has no Moz equivalent, since Moz's API never exposed individual link rows, only aggregate counts.

1) Go to **Seo Tools => Backlinks Checker => Backlink Details**

2) Pick a **Website** and, optionally, a **Live**/**Lost** filter


~~~~~~~~~~~~~~~~~~~~~~~~~~
Generate Backlinks Reports
~~~~~~~~~~~~~~~~~~~~~~~~~~

This section used to generate backlink reports of websites. We **did not recommend to use** this feature. 
**Use cron job** for report generation.
