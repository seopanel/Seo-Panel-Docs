.. title:: Article Submitter & Spinner Plugin for SEO Panel | Content Creation & Submission

.. meta::
   :description: Article Submitter & Spinner plugin for SEO Panel creates unique articles from keyword search results, spins content for variation, and submits to article directories and blogs automatically.
   :keywords: article submitter plugin, article spinner seo panel, content submission plugin, article directory submitter, seo panel article spinner


Article Submitter & Spinner
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. raw:: html

   <div style="background: linear-gradient(135deg, #134e4a 0%, #0f766e 50%, #0d9488 100%); border-radius: 10px; padding: 18px 24px; margin: 16px 0 28px 0; display: flex; align-items: center; justify-content: space-between; flex-wrap: wrap; gap: 14px; box-shadow: 0 4px 14px rgba(19,78,74,0.35);">
     <div style="display: flex; align-items: center; gap: 16px;">
       <div style="background: rgba(255,255,255,0.15); border-radius: 8px; width: 48px; height: 48px; display: flex; align-items: center; justify-content: center; flex-shrink: 0;">
         <i class="fas fa-edit" style="color: #fff; font-size: 22px;"></i>
       </div>
       <div>
         <div style="display: flex; align-items: center; gap: 8px; margin-bottom: 4px;">
           <span style="color: #fff; font-size: 16px; font-weight: 700; line-height: 1;">Article Submitter &amp; Spinner Plugin</span>
           <span style="background: rgba(255,255,255,0.2); color: #fff; font-size: 11px; font-weight: 600; padding: 2px 8px; border-radius: 20px; line-height: 1.5;">v2.0.0</span>
         </div>
         <div style="color: rgba(255,255,255,0.82); font-size: 13px; line-height: 1.4;">Create &amp; spin articles from search results, then <strong style="color:#fff;">submit to directories &amp; blogs</strong> automatically.</div>
       </div>
     </div>
     <a href="https://www.seopanel.org/plugin/l/119/article-submitter-and-spinner/" target="_blank"
        style="display: inline-flex; align-items: center; gap: 8px; background: #fff; color: #134e4a; padding: 10px 22px; border-radius: 7px; font-weight: 700; font-size: 14px; text-decoration: none; box-shadow: 0 2px 8px rgba(0,0,0,0.18); white-space: nowrap; transition: opacity .2s;"
        onmouseover="this.style.opacity='.88'" onmouseout="this.style.opacity='1'">
       <i class="fas fa-download"></i> Download
     </a>
   </div>

Article Submitter & Spinner combines content creation and automated submission into one workflow. Search any keyword to pull snippets from search results, assemble them into an article draft, spin the content to create unique variations, and then submit the article to your connected WordPress, WordPress.com, Tumblr or Blogger blogs — building backlinks at scale.

The plugin menu provides the following sections:

- **Project Manager** – Organise article creation by website
- **Article Manager** – Create and manage article drafts
- **Article Spinner** – Generate article content from keyword searches and spin for uniqueness
- **Article Submitter** – Submit saved articles to connected blogs
- **Skipped Submissions** – View submissions that were skipped during the process
- **Submission Reports** – Track submission results per article
- **Article Directory Manager** – Connect the WordPress/Tumblr/Blogger blogs articles get published to
- **Categories** – Manage reusable article/blog categories
- **HashTags** – Manage reusable hashtags for social-style blog platforms
- **Short Codes** – Manage reusable text snippets to insert into articles
- **Plugin Settings** – Configure user access and blog-connection API credentials (admin only)

Project Manager, Article Manager, Article Spinner, Article Submitter, Skipped Submissions and Submission Reports are all shown together, gated by the same **Allow user to access the project manager** setting - for non-admins without that permission, none of the six appear. Article Directory Manager, Categories, HashTags and Short Codes are gated separately by **Allow user to access the article directory manager**; Plugin Settings itself stays admin-only.

~~~~~~~~~~~~~~~
Project Manager
~~~~~~~~~~~~~~~

.. image:: ../_static/sp_as_project_manager.png
   :alt: Article Submitter Project Manager listing projects by website

Projects Manager organises articles by website. Filter by website to see the relevant projects.

**Creating a New Project**

1. Click **New Project**
2. Select the **Website**
3. Enter the **Project Name**
4. Click **Proceed** to save

**Project Actions**

- **Article Manager** – View articles within this project
- **Activate / Inactivate** – Toggle project status
- **Edit** – Rename the project
- **Delete** – Remove the project

~~~~~~~~~~~~~~~
Article Manager
~~~~~~~~~~~~~~~

.. image:: ../_static/sp_as_article_manager.png
   :alt: Article Submitter Article Manager listing article drafts with category and status

Article Manager lists all article drafts created under each project. Each article shows its title, project, category and status (not a user column).

**Creating a New Article**

Articles are typically created via the Article Spinner. You can also create one manually by clicking **New Article** and entering the title and content directly.

**Article Actions**

- **Inactivate** – Toggle the article's status
- **Edit Article** – Modify title and content
- **Copy Article** – Duplicate the article as a new draft
- **Submit Article** – Send this article to the Article Submitter
- **Delete** – Remove the article

~~~~~~~~~~~~~~~
Article Spinner
~~~~~~~~~~~~~~~

.. image:: ../_static/sp_as_spinner.png
   :alt: Article Submitter Article Spinner with keyword, language and country fields

The Article Spinner is the content generation engine. It searches a keyword (scoped by language and country, not a search-engine picker), fetches result snippets, and assembles them into a draft article which you can edit and spin.

**To generate and spin an article:**

1. Enter a **Keyword** to search
2. Select the **Language** and **Country** to search from (there's no separate search-engine picker)
3. Click **Search**
4. Review and edit the generated article draft in the text area
5. Click **Spin Article** to generate a unique variation using spin syntax (e.g. ``{word1|word2|word3}``)
6. Review the spun result
7. Click **Save Article** to save it to the Article Manager for submission

~~~~~~~~~~~~~~~~~
Article Submitter
~~~~~~~~~~~~~~~~~

.. image:: ../_static/sp_as_submitter.png
   :alt: Article Submitter article submission form with article dropdown

The Article Submitter sends a saved article to the connected blogs.

**To submit an article:**

1. Select the **Article** from the dropdown
2. Click **Proceed**

The submission process runs automatically, opening each connected blog in sequence and submitting the article content. The results are recorded in Submission Reports.

~~~~~~~~~~~~~~~~~~~~
Skipped Submissions
~~~~~~~~~~~~~~~~~~~~

.. image:: ../_static/sp_as_skipped.png
   :alt: Article Submitter Skipped Submissions filtered by article

Skipped Submissions lists, per article, which connected blogs were bypassed during a submission run. Filter by **Article**; the list shows **Website**, **Article** and an **Action** column with an **Undo Skip** option to retry that blog on the next submission run.

~~~~~~~~~~~~~~~~~~~~
Submission Reports
~~~~~~~~~~~~~~~~~~~~

.. image:: ../_static/sp_as_reports.png
   :alt: Article Submitter Submission Reports filters for project, article, website and period

Submission Reports shows the outcome of each article submission. Filter by **Project**, **Article**, **Website** and **Period** (date range) - there's no status filter. Each row shows the **Article**, **Website**, a **Submit Log**, **Status**, a **Reference** (e.g. the published post's URL) and when it was **Updated**, with a **Delete** action to remove that report entry.

~~~~~~~~~~~~~~~~~~~~~~~~~~
Article Directory Manager
~~~~~~~~~~~~~~~~~~~~~~~~~~

.. image:: ../_static/sp_as_directory_manager.png
   :alt: Article Submitter Article Directory Manager showing blog connection options

Despite the name, this isn't a list of classic article-directory submission targets - it's where you connect the actual **blogs** your articles get published to. Four connection types are supported:

- **Add Hosted WordPress Blog** – a self-hosted WordPress site, connected via XML-RPC (site name, URL, optional HTTP auth username/password)
- **Connect to WordPress.com** – OAuth connection to a WordPress.com-hosted blog
- **Connect to Tumblr** – OAuth connection to a Tumblr blog
- **Connect to Blogger** – via your Google account, connected from SEO Panel's core **Connections** page rather than from here

WordPress.com and Tumblr connections require their respective API credentials to be configured first under Plugin Settings.

The list columns are **Website**, **Type**, **Url**, **Public**, **Publish**, **Primary** (the default blog used for publishing) and **Status**.

**New/Edit Article Directory fields** (for the Hosted WordPress option): **Type**, **Article Directory Name**, **Article Directory Url**, an **Authentication** toggle (reveals Username/Password for HTTP-protected XML-RPC endpoints), **Category** and **HashTags** (multi-select, tied to the Categories/HashTags managers below), **Public**, **Publish Article** and **Primary Site Blog**.

**Actions:**

- **Activate / Inactivate** – Include or exclude a connected blog from submission runs
- **Edit** – Modify the connection's settings
- **Delete** – Remove a connection

~~~~~~~~~~
Categories
~~~~~~~~~~

.. image:: ../_static/sp_as_categories.png
   :alt: Article Submitter Categories manager

Categories are reusable labels you can attach to a blog connection (and select for an article) - manage them here before they show up in the Article Directory Manager's Category field. Search by name and filter by status; **New Category**, **Enable**, **Disable** and **Delete** are available in bulk.

~~~~~~~~
HashTags
~~~~~~~~

.. image:: ../_static/sp_as_hashtags.png
   :alt: Article Submitter HashTags manager

HashTags work the same way as Categories, but for platforms that use hashtags (e.g. Tumblr) instead of categories. Same search/status filter and bulk **New HashTag** / **Enable** / **Disable** / **Delete** actions.

~~~~~~~~~~~
Short Codes
~~~~~~~~~~~

.. image:: ../_static/sp_as_short_codes.png
   :alt: Article Submitter Short Code Manager

Short Codes are reusable text snippets - each has a **Short Code**, a **Description** and the actual **Content** it expands to - useful for boilerplate like a signature, disclaimer or affiliate link you want to insert into multiple articles without retyping it. Same search/status filter and bulk **New Short Code** / **Enable** / **Disable** / **Delete** actions.

~~~~~~~~~~~~~~~
Plugin Settings
~~~~~~~~~~~~~~~

.. image:: ../_static/sp_as_settings.png
   :alt: Article Submitter Plugin Settings showing blog API credential fields

- **Allow user to access the project manager** – When enabled, non-admin users can create projects, manage articles, use the spinner and submitter, and view reports
- **Allow user to access the article directory manager** – When enabled, non-admin users can manage blog connections, Categories, HashTags and Short Codes
- **WordPress.com App Client ID / Client Secret** – required before users can use the **Connect to WordPress.com** option
- **Tumblr Consumer Key / Consumer Secret** – required before users can use the **Connect to Tumblr** option
- **Article Post Types** – a comma-separated list of post-type labels (default: ``Promotion,Service,Product,Holiday,Event,Sale,Other``) offered when creating an article. Its own field label doesn't render in the UI (a blank label next to the textarea) - a real display bug in the plugin, not a sign the setting is missing.
