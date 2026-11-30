.. title:: Site Auditor | Core Web Vitals, AI Readiness Score & Technical SEO Audit

.. meta::
   :description: Run a full technical SEO audit - Core Web Vitals (LCP, CLS, INP) for desktop and mobile, an AI Readiness score, on-page issues, broken links, an internal link graph, and an XML sitemap generator - with Seo Panel's Site Auditor.



Site Auditor
~~~~~~~~~~~~~~~

~~~~~~~~~~~~~~
Create Project
~~~~~~~~~~~~~~

This section will help you to audit your website to know the stats related to SEO

1) Go to **Seo Tools => Site Auditor => Auditor Projects**

2) **Click on 'New Project' button**

3) Enter details as following screen shot

   .. image:: ../_static/sp_create_auditor_project.png

   - **Website** - Select a website needs to be audited

   - **Maximum number of pages to be checked** - Maximum number of pages needs to be audited(default value is `500`, it can be changed from `Auditor Settings`)  

   - **Exclude links** - Insert links separated with comma needs to be excluded to prevent infinite links in reports. **Eg:** /plugin/l/, &lang_code=

   - **Sitemap URL** - New in Seo Panel 7.0.0, optional. Fetch pages from this sitemap before crawling *Eg:* https://example.com/sitemap.xml. Leave blank for automatic discovery

   - **Exclude Extensions** - New in Seo Panel 7.0.0, optional. File extensions to skip, comma-separated. Leave blank to use the system default set under **Auditor Settings** below

   - **Check pagerank of pages** - Despite the name, this checks each page's Moz **Page Authority** and **Spam Score**, not Google PageRank (which Google discontinued in 2016 and this tool no longer queries at all - the label is simply left over from before that change). Needs a Moz API token configured. **Note:** it will increase the execution time of a project

   - **Check backlinks of pages** - Check backlinks of pages(**Note:** it will increase the execution time of a project)

   - **Check pages indexed or not** - Check index status of pages(**Note:** it will increase the execution time of a project)

   - **Store all links found in a page** - Store links found in pages for more detailed reports

   - **Check broken links in a page** - Check brocken links in pages(**Note:** it will increase the execution time of a project)

   - **Execute with cron** - Execute report generation with cron job. We recommened to **select 'Yes'** for better report generation.
   
   
You can also **edit, activate, deactivate and delete** projects using options available in the **Auditor Projects** page.


~~~~~~~~~~~~~~~~
Generate Reports
~~~~~~~~~~~~~~~~

This section help you to generate reports of site auditor projects.

We have 2 methods to generate reports, we **recommend to use cron job** method for report generation.

   - **Cron Job**
   
   1) Go to **Seo Tools => Site Auditor => Cron Command**
   
   2) Add following command to your cron tab

      .. code-block:: bash

         */15 * * * * php /opt/lampp/htdocs/seopanel/siteauditorcron.php
    
   
   - **Manual Report Generation**
   
   1) Go to **Seo Tools => Site Auditor => Auditor Projects**

   2) **Select 'Run Project'** from `Action` select box of corresponding project and proceed - you'll see live crawl progress and stats as pages are checked

~~~~~~~~~~~~~~~
Auditor Reports
~~~~~~~~~~~~~~~

This section will help you to understand different types of site auditor reports. Six tabs, all sharing the same **Project** filter:

1) Go to **Seo Tools => Site Auditor => Auditor Reports**

**Report Summary** (the default tab) - project-wide totals: overall SEO score, pages found/crawled, SEO metrics breakdown (page authority bands, indexed/backlinks counts), modern SEO feature coverage (mobile-friendly, HTTPS, Open Graph, Twitter Cards, robots.txt), areas for improvement, and duplicate meta counts

   .. image:: ../_static/sp_auditor_report_summary.png

**Link Reports** - one row per crawled page, with **Page Authority**, **Backlinks**, **Indexed**, **Robots**, **AI Bot**, **Mobile**, **HTTPS**, **OG**, **Twitter**, **Score** and **Broken** columns, plus filters for each of those - **MOZ Rank** from older versions is now the **Page Authority** filter

   .. image:: ../_static/sp_auditor_reports.png

**Click a page link** for a full per-page breakdown:

   .. image:: ../_static/sp_auditor_detailed_reports.png

   - **Performance Metrics** - SEO Score, **AI Readiness** (new in Seo Panel 7.0.0 - how well this page is set up to be read and cited by AI answer engines), Page Authority, Backlinks
   - **SEO Health** - Mobile Friendly, HTTPS, AI Robot Compatibility, robots.txt status, Open Graph, Twitter Cards, Structured Data, Heading Structure, FAQ-style content, Content Depth
   - **Core Web Vitals** - new in Seo Panel 7.0.0. Desktop and mobile LCP, CLS and INP, sourced from the same Google PageSpeed Insights key as :doc:`pagespeed-insights`, checked on a separate, slower cron cadence - shows **Not yet checked** until that cron has run for this page at least once
   - **Meta Tags**, **Search Engine Indexing**, **Links Overview** (total/external/internal) and a plain-English **Analysis Comments** list explaining what's driving the score

**Internal Link Graph** - new in Seo Panel 7.0.0. A visual map of how the project's pages link to each other

**Duplicate Title** / **Duplicate Description** / **Duplicate Keywords** - pages that share the same title, meta description or meta keywords, grouped with a count

   .. image:: ../_static/sp_auditor_report_duplicate.png

On **Report Summary** and **Link Reports**, you can also download or print the current view:

   - **PDF** - Click on `PDF icon` to download reports in PDF format

   - **Export** - Click on `Export Icon` to download reports in `.csv` format

   - **Print** - Click on `Print Icon` to print te reports


~~~~~~~~~~~~~~~~~
Score Information
~~~~~~~~~~~~~~~~~

New in Seo Panel 7.0.0. A reference page breaking down exactly how a page's SEO score is calculated - every factor (title/description length, Page Authority, backlinks, indexing, robots.txt, AI bot access, mobile-friendliness, HTTPS, Open Graph, Twitter Cards, broken status, link count) with its point value, out of a maximum possible score.

1) Go to **Seo Tools => Site Auditor => Score Information**

   .. image:: ../_static/sp_auditor_score_info.png

   
~~~~~~~~~~~~~~~~~~~~
Import Project Links
~~~~~~~~~~~~~~~~~~~~

You can also **import group of links** to site auditor project, if program failed to find any required links from your website. 

1) Go to **Seo Tools => Site Auditor => Import Project Links**

2) Enter details as following screen shot

   .. image:: ../_static/sp_auditor_import.png
   
   - **Project** - Select project to which links have to be imported
      
   - **Links** - Add project links to be imported separated with comma 
   
   **Eg:** https://www.seopanel.org/plugin/l/, https://www.seopanel.org/plugin/d/

3) Proceed with the values in the form, you will be redirected to projects page with the stats of import.


~~~~~~~~~~~~~~~~~
Sitemap Generator
~~~~~~~~~~~~~~~~~

You can also **generate sitemap** for your website using this feature. 

1) Go to **Seo Tools => Site Auditor => Sitemap Generator**

2) Enter details as following screen shot

   .. image:: ../_static/sp_auditor_sitemap.png
   
   - **Project** - Select a project to generate sitemap
   
   - **Sitemap Type** - Select type of sitemap according to your requirement
   
      - **XML** - Can be used to submit in google web master tools
   
      - **Text** - Can be used to submit in google web master tools 
   
      - **HTML** - Can be used to publish in your website 
   
   - **Compress sitemap files (.xml.gz)** - New in Seo Panel 7.0.0. Reduces file size by 70-90% - recommended for large sitemaps

   - **Generate sitemap index file** - New in Seo Panel 7.0.0. Creates a ``sitemap_index.xml`` alongside the regular sitemap, for when a site needs more than one sitemap file

   - **Change frequency** - Select frequency of search engine crawl

   - **Priority** - Select priority of search engine crawl

   - **Exclude Url** - Enter links separated with comma needs to be excluded from sitemap **Eg:** Eg: https://www.seopanel.org/plugin/l/, https://www.seopanel.org/plugin/d/
      
3) Proceed with the values in the form, you will get **download link** for generated sitemap as above screenshot.

4) **Click on sitemap link** to **download** the sitemap.


~~~~~~~~~~~~~~~~
Auditor Settings
~~~~~~~~~~~~~~~~

In this section you can configure site auditor general settings.

1) Go to **Seo Tools => Site Auditor => Auditor Settings**

2) Enter details as following screen shot

   .. image:: ../_static/sp_auditor_settings.png
   
   - **Maximum number of pages allowed per website** - The maximum number of pages can be crawled in a project(Default value is `500`) 
   
   - **Site auditor crawl delay between each pages** - Delay between each page reports generation(Default value is `20`). We recommend not decrease this value for betetr report generation. 
   
   - **Crawl relative links in a page** - Allow project to crawl the relative links in each page

   - **Exclude file extensions** - New in Seo Panel 7.0.0. The default comma-separated extension list new projects skip (*Eg:* ``zip,gz,pdf,mp4``) - a project's own **Exclude Extensions** field overrides this per-project

