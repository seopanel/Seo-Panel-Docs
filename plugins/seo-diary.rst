.. title:: SEO Diary Plugin for SEO Panel | SEO Task & Project Management

.. meta::
   :description: SEO Diary plugin for SEO Panel helps you track SEO work, manage tasks, record diary entries per project, assign tasks to team members and monitor progress with comments and notifications.
   :keywords: seo diary plugin, seo panel task management, seo project tracker, seo diary entries, team collaboration seo panel


SEO Diary
~~~~~~~~~~

.. raw:: html

   <div style="background: linear-gradient(135deg, #065f46 0%, #047857 50%, #059669 100%); border-radius: 10px; padding: 18px 24px; margin: 16px 0 28px 0; display: flex; align-items: center; justify-content: space-between; flex-wrap: wrap; gap: 14px; box-shadow: 0 4px 14px rgba(6,95,70,0.35);">
     <div style="display: flex; align-items: center; gap: 16px;">
       <div style="background: rgba(255,255,255,0.15); border-radius: 8px; width: 48px; height: 48px; display: flex; align-items: center; justify-content: center; flex-shrink: 0;">
         <i class="fas fa-book" style="color: #fff; font-size: 22px;"></i>
       </div>
       <div>
         <div style="display: flex; align-items: center; gap: 8px; margin-bottom: 4px;">
           <span style="color: #fff; font-size: 16px; font-weight: 700; line-height: 1;">SEO Diary Plugin</span>
           <span style="background: rgba(255,255,255,0.2); color: #fff; font-size: 11px; font-weight: 600; padding: 2px 8px; border-radius: 20px; line-height: 1.5;">v1.5.0</span>
         </div>
         <div style="color: rgba(255,255,255,0.82); font-size: 13px; line-height: 1.4;">Track all SEO work, tasks &amp; notes per project — <strong style="color:#fff;">team collaboration &amp; task management</strong> inside SEO Panel.</div>
       </div>
     </div>
     <a href="https://www.seopanel.org/plugin/l/116/seo-diary/" target="_blank"
        style="display: inline-flex; align-items: center; gap: 8px; background: #fff; color: #065f46; padding: 10px 22px; border-radius: 7px; font-weight: 700; font-size: 14px; text-decoration: none; box-shadow: 0 2px 8px rgba(0,0,0,0.18); white-space: nowrap; transition: opacity .2s;"
        onmouseover="this.style.opacity='.88'" onmouseout="this.style.opacity='1'">
       <i class="fas fa-download"></i> Download
     </a>
   </div>

SEO Diary is a project management and documentation plugin for SEO professionals. It enables you to organise SEO work into projects, create diary entries for each task completed, assign tasks to team members, track progress, and collaborate via comments — all within SEO Panel.

The plugin menu provides the following sections:

- **Projects Manager** – Create and manage SEO projects per website
- **Project Summary** – Overview of all diary entries and task status per project
- **Diary Manager** – View, filter and manage all diary entries across projects
- **My Tasks** – Personal task list filtered to the logged-in user
- **Diary Comments** – View and respond to comments on diary entries
- **Settings** – Configure user access and due-date reminder emails (admin only)
- **Features & Support** – About this plugin, with a link to report issues or request features

~~~~~~~~~~~~~~~~
Projects Manager
~~~~~~~~~~~~~~~~

.. image:: ../_static/sp_sd_projects.png
   :alt: SEO Diary Projects Manager listing projects by website and status

Projects Manager organises your SEO work into named projects tied to a website. Admins can filter the project list by user.

**Creating a New Project**

1. Click **New Project**
2. Select the **Website**
3. Enter the project **Name**
4. Enter a **Description**
5. Click **Proceed** to save

**Project Actions**

- **Diary Manager** – View all diary entries for this project
- **Project Summary** – View the summary report for this project
- **Activate / Inactivate** – Toggle the project's status
- **Edit** – Modify project details
- **Delete** – Remove the project

~~~~~~~~~~~~~~~
Project Summary
~~~~~~~~~~~~~~~

.. image:: ../_static/sp_sd_project_summary.png
   :alt: SEO Diary Project Summary listing a project's diary entries with comment counts

Project Summary shows a selected project's description followed by every diary entry logged under it, each with its own description and comment count. Use this to quickly review what's been done (and discussed) on an SEO campaign without switching to Diary Manager.

~~~~~~~~~~~~~~
Diary Manager
~~~~~~~~~~~~~~

.. image:: ../_static/sp_sd_diary_manager.png
   :alt: SEO Diary Diary Manager listing entries with category, due date, assignee and status

Diary Manager is where individual SEO task entries are logged. Each diary entry records a specific piece of work done for a project, including its category, assignee, due date, and completion status.

**Filters available:**

- Project, Category, Assignee, Keywords, Status, and a Sort by/direction control (not a date range)

**Creating a New Diary Entry**

.. image:: ../_static/sp_sd_new_diary.png
   :alt: SEO Diary New Diary form with project, category, assignee, due date and status fields

1. Click **New Diary**
2. Select the **Project**
3. Select the **Category** - the built-in categories are **Todo**, **Notification**, **Directory submission**, **Newsletter**, **Social Media Submission** and **General** (not freely editable per-project SEO categories)
4. Enter a **Title** for the task
5. Enter a **Description** of the work done or to be done
6. Select an **Assignee** (team member responsible)
7. Set the **Due Date** (``YYYY-MM-DD``)
8. Set the **Status** - **New**, **Inprogress**, **Feedback**, **Blocked**, **Closed** or **Cancelled** (there's no "Open" or "Completed" status)
9. Check **Email Notification** to send an alert to the assignee
10. Click **Proceed** to save

**Diary Entry Actions**

- **Edit** – Update the entry
- **Comments** – Add or view discussion comments on the entry
- **Delete** – Remove the entry

~~~~~~~~
My Tasks
~~~~~~~~

.. image:: ../_static/sp_sd_my_tasks.png
   :alt: SEO Diary My Tasks listing entries assigned to the current user

My Tasks shows all diary entries assigned to the currently logged-in user. Filter by Project, Keywords, Status and sort order to focus on what needs attention. This gives each team member a personal to-do view without seeing unrelated projects.

~~~~~~~~~~~~~~~
Diary Comments
~~~~~~~~~~~~~~~

.. image:: ../_static/sp_sd_diary_comments.png
   :alt: SEO Diary Diary Comments thread for one diary entry, with a dropdown to switch entries

Diary Comments shows one diary entry's comment thread at a time - a **Name** dropdown (titled by entry name) lets you switch between all of your diary entries without leaving the page. There's no project filter or keyword search here; use Diary Manager's own **Comments** action, or this page's dropdown, to jump to a specific entry's thread. Add a new comment at the bottom and click **Add Comment**.

~~~~~~~~
Settings
~~~~~~~~

.. image:: ../_static/sp_sd_settings.png
   :alt: SEO Diary Plugin Settings with project-manager access and reminder-email toggles

Plugin Settings (admin only):

- **Allow user to access projects manager** – When enabled, non-admin users can view and manage projects, diary entries and their own tasks
- **Send due-date reminder emails** – When enabled, a cron job emails the assignee (and reminds again the day a task is due and the day after, if still not completed) ahead of each diary entry's due date - see **Due-Date Reminder Cron** below

~~~~~~~~~~~~~~~~~~~~~~
Due-Date Reminder Cron
~~~~~~~~~~~~~~~~~~~~~~

With **Send due-date reminder emails** enabled above, add this to your server's crontab to actually send them - SEO Diary doesn't run it on its own:

.. code-block:: bash

   0 8 * * * php /path/to/seopanel/plugins/SeoDiary/diarycron.php

Run once a day, it emails the assignee of any open (not Closed/Cancelled) diary entry due tomorrow, due today, or overdue - worded accordingly - skipping any entry it already reminded about today.
