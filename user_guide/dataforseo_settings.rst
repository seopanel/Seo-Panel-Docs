.. title:: DataForSEO Settings | Backlinks, Reviews, SERP & Search Volume

.. meta::
   :description: Connect a DataForSEO account to power Backlink Checker, Saturation Checker, Review Checker, SERP Checker, Search Volume and Google AI Overview tracking in Seo Panel.


DataForSEO Settings
~~~~~~~~~~~~~~~~~~~~

New in Seo Panel 7.0.0. DataForSEO is an alternative data source several checker tools can use instead of (or alongside) a direct crawl: Review Checker, Backlink/Saturation Checker, SERP Checker, and the new Keyword Search Volume and Google AI Overview tracking under **AI SERP Overview**.

1) Go to **Admin Panel => System Settings => DataForSEO Settings**

2) **Click on `Click here to get Free DataForSEO account`** link if you don't already have one

   https://dataforseo.com/

3) Enter details as following screen shot

   .. image:: ../_static/sp_settings_dataforseo.png

   - **Enable DataForSEO** - Master switch for this integration. Leave this on **No** until your API login/password are saved - every sub-toggle below is ignored while this is off

   - **API Login** / **API Password** - Credentials from your DataForSEO dashboard

   - **DataForSEO Balance($)** - Your remaining account balance, shown read-only once connected

   - **Enable for Backlink and Saturation Checker** - Despite the name, this one currently only affects the **Search Engine Saturation Checker**: it switches its indexed-page ``site:`` count from a direct search-engine crawl to DataForSEO's own count

   - **Enable Sandbox** - Use DataForSEO's sandbox (test) endpoints instead of live ones - no real credits are spent, but results are dummy data. Useful while wiring things up

   - **Enable for Review Checker** - Use DataForSEO for the async Google/Trustpilot/TripAdvisor Review Checker

   - **Enable for SERP Checker** - Use DataForSEO as a source for the Keyword Position Checker, and feeds the AI Overview presence/citation data shown on **AI SERP Overview** and **SERP Results Archive**

   - **Enable for Search Volume** - Turns on the **Search Volume** column shown alongside your tracked keywords (see :ref:`Keyword Position Summary <keyword-position-summary>`)

   - **Enable DataForSEO for Backlink Checker** - The actual Backlink Checker toggle: replaces Moz's backlink-count fields with DataForSEO's real link-graph data (backlinks, referring domains) plus an extra **Broken Backlinks** count Moz doesn't provide. The Moz call for Rank Checker's Domain/Page Authority still runs either way

   **Click on `Verify connection`** link to confirm your login/password are valid before relying on them
