.. title:: Social Media Manager Plugin for SEO Panel | Auto Post to Facebook, LinkedIn & Twitter

.. meta::
   :description: Social Media Manager plugin for SEO Panel lets you schedule and auto-post status updates to Facebook, LinkedIn and Twitter from a single dashboard with cron automation and submission reports.
   :keywords: social media manager plugin, seo panel social media, auto post facebook linkedin twitter, social media scheduler seo panel, social media automation


Social Media Manager
~~~~~~~~~~~~~~~~~~~~

.. raw:: html

   <div style="background: linear-gradient(135deg, #1d4ed8 0%, #2563eb 50%, #3b82f6 100%); border-radius: 10px; padding: 18px 24px; margin: 16px 0 28px 0; display: flex; align-items: center; justify-content: space-between; flex-wrap: wrap; gap: 14px; box-shadow: 0 4px 14px rgba(29,78,216,0.35);">
     <div style="display: flex; align-items: center; gap: 16px;">
       <div style="background: rgba(255,255,255,0.15); border-radius: 8px; width: 48px; height: 48px; display: flex; align-items: center; justify-content: center; flex-shrink: 0;">
         <i class="fas fa-share-alt" style="color: #fff; font-size: 22px;"></i>
       </div>
       <div>
         <div style="display: flex; align-items: center; gap: 8px; margin-bottom: 4px;">
           <span style="color: #fff; font-size: 16px; font-weight: 700; line-height: 1;">Social Media Manager Plugin</span>
           <span style="background: rgba(255,255,255,0.2); color: #fff; font-size: 11px; font-weight: 600; padding: 2px 8px; border-radius: 20px; line-height: 1.5;">v4.0.0</span>
         </div>
         <div style="color: rgba(255,255,255,0.82); font-size: 13px; line-height: 1.4;">Schedule &amp; auto-post to <strong style="color:#fff;">Facebook, LinkedIn &amp; Twitter</strong> — manage all social updates from SEO Panel.</div>
       </div>
     </div>
     <a href="https://www.seopanel.org/plugin/l/23/social-media-manager/" target="_blank"
        style="display: inline-flex; align-items: center; gap: 8px; background: #fff; color: #1d4ed8; padding: 10px 22px; border-radius: 7px; font-weight: 700; font-size: 14px; text-decoration: none; box-shadow: 0 2px 8px rgba(0,0,0,0.18); white-space: nowrap; transition: opacity .2s;"
        onmouseover="this.style.opacity='.88'" onmouseout="this.style.opacity='1'">
       <i class="fas fa-download"></i> Download
     </a>
   </div>

Social Media Manager automates the scheduling and posting of status updates to major social networks — Facebook, LinkedIn, Twitter, Pinterest and Google My Business — directly from SEO Panel. Organise posts into projects, schedule them with a date and time, run them via cron, and track submission results.

The plugin menu provides the following sections:

- **Projects Manager** – Organise social media campaigns by website
- **Post Manager** – Create and manage scheduled social media posts
- **Connection Manager** – Create and authorise the accounts/pages you post to
- **Submission Reports** – View posting results and delivery status
- **Social Media Manager** – Configure each platform's API app credentials (admin only)
- **Cron Command** – Set up automated posting (admin only)
- **Plugin Settings** – Configure user access (admin only)

~~~~~~~~~~~~~~~~
Projects Manager
~~~~~~~~~~~~~~~~

Projects Manager organises your social media campaigns. Each project is linked to a website and contains a collection of posts. Filter by website and status.

.. image:: ../_static/sp_sme_projects_manager.png
   :alt: Social Media Manager Projects Manager listing campaigns with website, created date and status

**Creating a New Project**

1. Click **New Project**
2. Select the **Website**
3. Enter the project **Name**
4. Click **Proceed** to save

**Project Actions**

- **Post Manager** – View and manage posts within this project
- **Activate / Inactivate** – Toggle project status
- **Edit** – Modify project details
- **Delete** – Remove the project

~~~~~~~~~~~~
Post Manager
~~~~~~~~~~~~

Post Manager is where individual social media posts are created and scheduled. Filter posts by website, project, status, keywords and date range.

**Creating a New Post**

.. image:: ../_static/sp_sme_new_post.png
   :alt: Social Media Manager New Status form with content fields and per-platform connections to target

1. Click **New Status**
2. Select the **Project**
3. Enter the target **URL** to share — click **Crawl Meta Data** to auto-fill the Title and Description from that page
4. Enter the post **Title** (with character counter)
5. Enter the **Description** (with character counter)
6. Enter **Tags** (optional, with character counter)
7. Enter an **Image URL** or upload an image for the post
8. Set the **Scheduled Time** — date and hour for when the post should be published
9. Under **Social Media Connections**, each platform lists your connected accounts/pages for it - select which ones this post should go out to (a platform with no connected account shows "No connections found" and a link to create one)
10. Click **Proceed** to save

**Post Actions**

- **Post Now** – Immediately submit the post to connected social accounts
- **Activate / Inactivate** – Include or exclude from cron scheduling
- **Edit** – Modify the post
- **Delete** – Remove the post

~~~~~~~~~~~~~~~~~~
Connection Manager
~~~~~~~~~~~~~~~~~~

Connection Manager is where you create a named connection for one platform, then authorise it so SEO Panel can post through it. A connection isn't the OAuth app itself - that's configured once, admin-side, in Social Media Manager below; a connection is your own account/page under that app.

.. image:: ../_static/sp_sme_connection_manager.png
   :alt: Social Media Manager Connection Manager listing connections with source, user, status and connection info

**Supported Platforms**

- **LinkedIn**
- **Twitter**
- **Facebook**
- **Pinterest**
- **Google My Business**

**Creating a New Connection**

.. image:: ../_static/sp_sme_new_connection.png
   :alt: Social Media Manager New Connection form with name, source and submission pages fields

1. Click **New Connection**
2. Enter a **Name** (internal label)
3. Select the **Source** platform
4. Set the **Submission Pages** — for Twitter and LinkedIn this is fixed to your profile URL; for Facebook, Pinterest and Google My Business, enter one or more page/board/profile URLs you manage (add more with the **+** button). You can fill these in by hand, or leave it to **Crawl Submission Pages** (see below) once connected
5. Click **Proceed** to save

**Connecting an Account**

1. Select **Connect** from a connection's action dropdown
2. You will be redirected to the platform's OAuth authorisation page
3. Approve the connection and you will be redirected back to SEO Panel

Once connected, the connection's **Status** and **Connection Info** update, and it becomes available to target from Post Manager.

**Connection Actions**

- **Connect** – Authorise this connection via the platform's OAuth flow (shown while not yet connected)
- **Disconnect** – Revoke the authorisation (shown once connected)
- **Crawl Submission Pages** – Re-discover the pages/boards you manage on a connected account and add any new ones (Facebook, Pinterest and Google My Business only - not available for Twitter/LinkedIn)
- **Edit** – Modify the connection's name, source or submission pages
- **Delete** – Remove the connection

~~~~~~~~~~~~~~~~~~~~
Submission Reports
~~~~~~~~~~~~~~~~~~~~

Submission Reports shows the result of each post submission attempt. Filter by **Project**, **Post**, **Connection**, **Status** and date **Period**. Each report entry shows the post, the connection (platform) it was sent to, a link to the published post, its project, status, submission method, scheduled time, published time and a submission log.

~~~~~~~~~~~~~~~~~~~~~
Social Media Manager
~~~~~~~~~~~~~~~~~~~~~

Social Media Manager (admin only) is where the API app credentials for each platform are configured, once, for the whole install - every user's Connection Manager authorises against these.

.. image:: ../_static/sp_sme_media_list.png
   :alt: Social Media Manager admin list of platforms with status

The list shows all 5 platforms (LinkedIn, Twitter, Facebook, Pinterest, Google My Business), each with its own **Activate/Inactivate** toggle to control whether it's offered anywhere in the plugin. Click a platform, or select **Edit**, to configure it:

.. image:: ../_static/sp_sme_edit_media.png
   :alt: Social Media Manager Edit Media form with app credentials and callback URL

- **LinkedIn** – Client ID, Client Secret
- **Twitter** – Consumer key, Consumer secret
- **Facebook** – Application Id, Secret Key
- **Pinterest** – Application Id, Secret Key
- **Google My Business** – Google API Client Id, Google API Client Secret

Each platform also shows a read-only **Callback URL** - set this in that platform's own developer app settings so its OAuth redirect reaches this install.

~~~~~~~~~~~~
Cron Command
~~~~~~~~~~~~

The Cron Command section (admin only) provides the command to automate post scheduling. Add it to your server crontab to publish scheduled posts without manual triggering.

Access via **Admin Panel → Social Media Manager → Cron Command** to get the exact pre-filled command for your installation. The default schedule runs every hour:

.. code-block:: bash

   0 * * * * php /path/to/seopanel/plugins/socialmediaengine/socialmediaenginecron.php

~~~~~~~~~~~~~~~
Plugin Settings
~~~~~~~~~~~~~~~

.. image:: ../_static/sp_sme_plugin_settings.png
   :alt: Social Media Manager Plugin Settings

- **Allow user to access project manager** – When enabled, non-admin users can access Projects Manager, Post Manager, Connection Manager and Submission Reports
