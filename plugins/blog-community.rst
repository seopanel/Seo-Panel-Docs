.. title:: Blog Community Plugin for SEO Panel | Automated Blog Discovery & Comment Submission

.. meta::
   :description: Blog Community plugin for SEO Panel automatically crawls Google News RSS feeds to find blog posts by keyword across WordPress, Blogger, Reddit and more — submit comments with backlinks using up to 10 templates per project.
   :keywords: blog community plugin, seo panel blog community, automated blog commenting, blog comment backlinks, google news rss blog discovery, seo panel comment submission, multi-platform blog outreach


Blog Community
~~~~~~~~~~~~~~

.. raw:: html

   <div style="background: linear-gradient(135deg, #1e40af 0%, #2563eb 50%, #1d4ed8 100%); border-radius: 10px; padding: 18px 24px; margin: 16px 0 28px 0; display: flex; align-items: center; justify-content: space-between; flex-wrap: wrap; gap: 14px; box-shadow: 0 4px 14px rgba(30,64,175,0.35);">
     <div style="display: flex; align-items: center; gap: 16px;">
       <div style="background: rgba(255,255,255,0.15); border-radius: 8px; width: 48px; height: 48px; display: flex; align-items: center; justify-content: center; flex-shrink: 0;">
         <i class="fas fa-comments" style="color: #fff; font-size: 22px;"></i>
       </div>
       <div>
         <div style="display: flex; align-items: center; gap: 8px; margin-bottom: 4px;">
           <span style="color: #fff; font-size: 16px; font-weight: 700; line-height: 1;">Blog Community Plugin</span>
           <span style="background: rgba(255,255,255,0.2); color: #fff; font-size: 11px; font-weight: 600; padding: 2px 8px; border-radius: 20px; line-height: 1.5;">v3.0.0</span>
         </div>
         <div style="color: rgba(255,255,255,0.82); font-size: 13px; line-height: 1.4;">Discover blogs via <strong style="color:#fff;">Google News RSS</strong> and auto-submit comments across WordPress, Blogger, Reddit &amp; more.</div>
       </div>
     </div>
     <a href="https://www.seopanel.org/plugin/l/12/blog-community/" target="_blank"
        style="display: inline-flex; align-items: center; gap: 8px; background: #fff; color: #1e40af; padding: 10px 22px; border-radius: 7px; font-weight: 700; font-size: 14px; text-decoration: none; box-shadow: 0 2px 8px rgba(0,0,0,0.18); white-space: nowrap; transition: opacity .2s;"
        onmouseover="this.style.opacity='.88'" onmouseout="this.style.opacity='1'">
       <i class="fas fa-download"></i> Download
     </a>
   </div>

Blog Community automatically crawls Google News RSS feeds to find blog posts matching your target keyword across platforms like WordPress, Blogger, Reddit, and more — then submits comments with your backlink to those posts. Each project stores up to 10 comment templates that are rotated during submission, and every submission is logged with HTTP status, response, and error details so you can track which comments have been submitted and approved.

Requires **SEO Panel 6.0.0** or higher.

The plugin menu provides the following sections:

- **Projects Manager** – Create and manage blog commenting campaigns per website
- **Blog Links** – Browse every blog link discovered by a project and submit comments
- **Import Blog Links** – Manually add blog URLs to an existing project
- **View Reports** – A stats dashboard summarising a project's links, submissions and approvals
- **Submission Logs** – Every comment submission attempt, with HTTP status and response details
- **Blog Types** – The blogging platforms Blog Community can discover and post to (admin only)
- **Cron Command** – Set up automated comment submission (admin only)
- **Plugin Settings** – Configure user access and submission limits (admin only)

~~~~~~~~~~~~~~~~
Projects Manager
~~~~~~~~~~~~~~~~

Projects Manager lists all blog community campaigns. Each project shows its keyword, website, blog type, maximum links limit, crawled links count, and status.

.. image:: ../_static/sp_bc_project_manager.png
   :alt: Blog Community Projects Manager

Filter the list by **Website** to focus on a specific site.

**Creating a New Project**

1. Click **New Project**
2. Select the **Website** the backlinks will point to
3. Enter the project **Name**
4. Enter the **Keyword** — used to search Google News RSS feeds for relevant blog posts (e.g. ``seo tips``, ``wordpress tutorials``)
5. Select the **Blog Type** — which blogging platform to search and post to (defaults to Hosted WordPress; see `Blog Types`_ below for the full list)
6. Select the **Language** and **Country** for the blog search
7. Enter the **Link Title** — the anchor text used when your link is inserted into the comment. Multiple title variations can be separated by pipe ``|`` (e.g. ``SEO Panel|SEO Tool|Free SEO Software``)
8. Enter the **Comment Email** — the email address submitted with each comment
9. Enter the **Maximum Blog Links** — how many blog URLs to discover and store (max set in Plugin Settings)
10. Enter up to **10 comment templates** (Comment 1 through Comment 10). Comment 1 is required; the rest are optional. The plugin rotates through these during submission for variety
11. Click **Proceed** to save

**Project Actions**

- **Run Project** – Start the keyword crawl to discover blog URLs
- **View Reports** – Open this project's stats dashboard
- **Import Links** – Manually add blog URLs to this project
- **Copy Project** – Duplicate this project (useful for creating variations)
- **Activate / Inactivate** – Toggle the project's status
- **Edit** – Modify project settings
- **Delete** – Remove the project

~~~~~~~~~~~~~~~~~~~
Supported Platforms
~~~~~~~~~~~~~~~~~~~

Blog Community supports posting to multiple blogging platforms. Platform support is actively expanding:

+---------------------+----------------+
| Platform            | Status         |
+=====================+================+
| WordPress.com       | Active         |
+---------------------+----------------+
| Hosted WordPress    | Active         |
+---------------------+----------------+
| Blogger / Blogspot  | Coming Soon    |
+---------------------+----------------+
| Tumblr              | Coming Soon    |
+---------------------+----------------+
| Reddit              | Coming Soon    |
+---------------------+----------------+
| LiveJournal         | Coming Soon    |
+---------------------+----------------+
| Medium              | Coming Soon    |
+---------------------+----------------+

~~~~~~~~~~~
Run Project
~~~~~~~~~~~

Running a project starts the Google News RSS crawl. SEO Panel queries the RSS feed using the project's keyword and country/language settings, collects matching blog post URLs, and saves them into the project's link list.

.. image:: ../_static/sp_bc_run_project.png
   :alt: Blog Community Run Project live console

The Run Project view shows a live console with timestamped entries:

- **Pages Found** – Total blog URLs discovered so far
- **Checked Links** – Links verified as accessible
- **Active Links** – Links confirmed as live
- **Inactive Links** – Links that returned an error

The crawl proceeds automatically, loading a batch of results, then waiting before the next batch. Click the **Click Here to run project** link to restart or continue the crawl manually. Press **Escape** to stop.

Once the crawl completes, a success message confirms the number of links saved and directs you to View Reports to begin submitting comments.

~~~~~~~~~~~~
View Reports
~~~~~~~~~~~~

View Reports is a stats dashboard for one project: stat cards (Blog Links, Submitted, Approved, Active), a submission distribution donut chart, a Summary Statistics breakdown, and a latest-10 preview of both blog links and submission logs, each with a button through to its own full page (**Blog Links**, below).

.. image:: ../_static/sp_bc_reports.png
   :alt: Blog Community View Reports dashboard

~~~~~~~~~~
Blog Links
~~~~~~~~~~

Blog Links is the full, filterable list of every blog post a project's crawl (or an import) has discovered - this is also what **View All Blog Links** on View Reports opens.

.. image:: ../_static/sp_bc_blog_links.png
   :alt: Blog Community blog links list

Filter the list by:

- **Website** and **Project**
- **Status** – Active or Inactive links
- **Submitted** – Yes / No (whether a comment has been submitted)
- **Approved** – Yes / No (whether the submitted comment was approved by the blog)

Each link entry shows the blog title, description, URL, blog type, submission status, approval status, and active status.

**Link Actions**

- **Submit Comment** – Submit a comment to this blog (only available for links not yet submitted, if permission is granted)
- **Check Submission** – Open this link's own Submission Log popup, showing every attempt made for it:

  .. image:: ../_static/sp_bc_submission_logs.png
     :alt: Blog Community per-link Submission Log popup

- **Check Status** – Verify the link is still live
- **Activate / Inactivate** – Include or exclude this link from submissions
- **Delete** – Remove the link from the project

~~~~~~~~~~~~~~~
Submission Logs
~~~~~~~~~~~~~~~

Submission Logs is the full history of every comment submission attempt across a project (or every project for a website), filterable by **Website** and **Project** - also reachable as **View All Logs** on View Reports. Every attempt is logged with its target URL, attempt time, HTTP status code, success/failure status, and response body.

.. image:: ../_static/sp_bc_submission_logs_manager.png
   :alt: Blog Community submission logs manager

~~~~~~~~~~~~~~~~~~
Import Blog Links
~~~~~~~~~~~~~~~~~~

Import Blog Links lets you manually add known blog URLs to an existing project — useful when you already have a list of target blogs. Duplicate URLs are validated automatically.

1. Select the **Project**
2. Paste the blog URLs into the **URLs** field, separated by commas

   *Example:* ``https://www.example-blog.com/post-1, https://www.another-blog.com/article``

3. Click **Proceed**

The imported links are added to the project's link list and are immediately available in Blog Links for comment submission.

~~~~~~~~~~
Blog Types
~~~~~~~~~~

Blog Types (admin only) lists the blogging platforms currently available to project creation - only platforms marked to show in the frontend appear here and in a project's **Blog Type** dropdown, matching the **Active** platforms in `Supported Platforms`_ above. Each entry shows its name, domain, platform type (how posting is implemented - Form Post, Reddit API, Tumblr API, Disqus API or WordPress REST), site domain, and status.

.. image:: ../_static/sp_bc_blog_types.png
   :alt: Blog Community Blog Types manager

New blog types can be added, edited or deactivated from here - useful for pointing the plugin at a self-hosted WordPress install or another site running one of the supported platform types.

~~~~~~~~~~~~
Cron Command
~~~~~~~~~~~~

The Cron Command section (admin only) provides the server command to automate blog link discovery and comment submission on a schedule. Access via **Admin Panel → Blog Community → Cron Command** for the pre-filled command for your installation.

~~~~~~~~~~~~~~~
Plugin Settings
~~~~~~~~~~~~~~~

- **Allow user to access project manager** – When enabled, non-admin users can create and manage projects, run projects, view reports and import links
- **Allow user to submit comment to blog** – When enabled, non-admin users can submit comments from Blog Links
- **Allow user to submit comment to a blog more than one time** – When enabled, the same blog URL can receive multiple comment submissions from the same project
- **Maximum number of blog links per project** – The maximum number of blog URLs that can be collected per project (default: 100)
