.. title:: SEO Panel Upgrade Guide | Step-by-Step Update Instructions

.. meta::
   :description: Complete SEO Panel upgrade guide covering backup procedures, manual upgrade steps, database migration, Docker upgrade and rollback instructions.

SEO Panel Upgrade
=================

.. raw:: html

   <div style="background: linear-gradient(135deg, #1a6b3c 0%, #2d9e5f 50%, #34a85a 100%); border-radius: 10px; padding: 14px 20px; margin: 16px 0 28px 0; display: flex; align-items: center; justify-content: space-between; flex-wrap: wrap; gap: 12px; box-shadow: 0 4px 14px rgba(26,107,60,0.35);">
     <div style="display: flex; align-items: center; gap: 14px;">
       <div style="background: rgba(255,255,255,0.15); border-radius: 8px; width: 42px; height: 42px; display: flex; align-items: center; justify-content: center; flex-shrink: 0;">
         <i class="fas fa-download" style="color: #fff; font-size: 20px;"></i>
       </div>
       <div>
         <div style="display: flex; align-items: center; gap: 8px; margin-bottom: 3px;">
           <span style="color: #fff; font-size: 15px; font-weight: 700; line-height: 1;">SEO Panel</span>
           <span style="background: rgba(255,255,255,0.2); color: #fff; font-size: 11px; font-weight: 600; padding: 2px 8px; border-radius: 20px; line-height: 1.5;">Latest</span>
           <span style="background: rgba(255,255,255,0.15); color: #fff; font-size: 11px; font-weight: 600; padding: 2px 8px; border-radius: 20px; line-height: 1.5;">Free</span>
         </div>
         <div style="color: rgba(255,255,255,0.85); font-size: 12px; line-height: 1.4;">Download the latest stable release and get started in minutes.</div>
       </div>
     </div>
     <a href="https://www.seopanel.org/download/" target="_blank"
        style="display: inline-flex; align-items: center; gap: 8px; background: #fff; color: #1a6b3c; padding: 9px 20px; border-radius: 7px; font-weight: 700; font-size: 14px; text-decoration: none; box-shadow: 0 2px 8px rgba(0,0,0,0.18); white-space: nowrap;"
        onmouseover="this.style.opacity='.88'" onmouseout="this.style.opacity='1'">
       <i class="fas fa-download"></i> Download
     </a>
   </div>

.. admonition:: Critical - Read Before Upgrading

   - **Always backup** your database and files before upgrading
   - Test the upgrade on a staging environment first if possible
   - Plan for maintenance window - put site in maintenance mode
   - Keep the old version until you confirm the upgrade is successful
   - Document your current version and target version


Upgrade Methods
---------------

**Method 1: One-Click Online Upgrade (Recommended)**

SEO Panel can check for and install updates on its own from
**Admin Panel → About Us → Version** - see below, no FTP/SSH or manual
download needed for the common case.

**Method 2: Hosting Panel Tools**

Use **Softaculous / Installatron / Webuzo / AMPPS** one-click upgrade
tools, if your host provides one for SEO Panel specifically.

**Method 3: Manual Upgrade**

Follow the detailed steps below for manual upgrade with full control -
needed if you've modified core files, or the online upgrade's
preflight check fails (e.g. ``tmp/`` or the app directory itself isn't
writable by PHP).

**Method 4: Docker Upgrade**

See Docker Upgrade section for containerized deployments.


Recommended: One-Click Online Upgrade
----------------------------------------

1. Go to **Admin Panel → About Us → Version**

   .. image:: ../_static/sp_version_page.png

   - **Installed Version** - read from the database (``SP_VERSION_NUMBER``), always accurate even if a sample config file elsewhere still shows an older default
   - **Check for Updates** - a read-only check against seopanel.org's own version endpoint

2. **Click "Check for Updates"**

   .. image:: ../_static/sp_version_checked.png

   If you're already current, that's it - nothing else to do. If a
   newer version exists, an **Upgrade Now** button appears in its place.

3. **Click "Upgrade Now"**

   A confirmation dialog explains exactly what happens: SEO Panel
   downloads the latest release and replaces your application files
   automatically (backing up anything it overwrites first), then
   redirects you straight into the same database-migration wizard
   covered below.

   .. admonition:: Important

      This does **not** back up your database - take your own backup
      first (see Complete Backup Procedure below). It also only
      replaces files; any of your own modifications to core files are
      overwritten (backed up, but overwritten) rather than merged.

4. **Finish the database migration**

   You land on :ref:`install/upgrade.php <upgrade-wizard-screens>`
   automatically - the exact same requirements check and completion
   screens as the manual method's final step.

**Already uploaded the new files yourself** (FTP/SSH, outside SEO
Panel)? The same Version page has a **Run Database Migration** button
that skips straight to the migration wizard without trying to download
anything - useful if you prefer to replace files by hand but don't want
to type the ``install/upgrade.php`` URL from memory.


Pre-Upgrade Checklist (Manual Method)
----------------------------------------

Before starting a manual upgrade, complete these essential steps:

1. **Check Current Version**

   **Admin Panel → About Us → Version** shows your real installed
   version, read from the database - not something shown on the
   dashboard itself.

2. **Review Release Notes**

   Visit https://www.seopanel.org/changelog/ to review changes and breaking updates.

3. **Check PHP Compatibility**

   Ensure your server meets the requirements for the new version:

   .. code-block:: bash

      php -v  # Should be PHP 8.1 or higher - see requirements.rst

4. **Verify Disk Space**

   Ensure you have enough disk space (at least 500MB free recommended).

5. **Put Site in Maintenance Mode**

   Create a maintenance page or use your hosting control panel to enable maintenance mode.


Complete Backup Procedure
--------------------------

**Critical:** Never skip this step!

1. **Backup Database**

   .. code-block:: bash

      # Using mysqldump
      mysqldump -u seopanel_user -p seopanel_db > seopanel_backup_$(date +%Y%m%d_%H%M%S).sql

      # Or using MySQL Workbench / phpMyAdmin export feature

2. **Backup Files**

   .. code-block:: bash

      # Create complete backup of SEO Panel directory
      tar -czf seopanel_backup_$(date +%Y%m%d_%H%M%S).tar.gz /path/to/seopanel/

      # Or using FTP client, download the entire seopanel folder

3. **Verify Backups**

   .. code-block:: bash

      # Check backup file exists and has content
      ls -lh seopanel_backup_*.sql
      ls -lh seopanel_backup_*.tar.gz

4. **Store Backups Safely**

   - Copy backups to a different server or local machine
   - Do not store backups in the same directory as SEO Panel


Manual Upgrade Steps
--------------------

1. **Rename Current Installation**

   .. code-block:: bash

      # Via SSH/Terminal
      cd /var/www/html  # or your web root
      mv seopanel seopanel_old_$(date +%Y%m%d)

      # Or via FTP: Rename seopanel to seopanel_old

   This preserves your old installation for quick rollback if needed.

2. **Download Latest Version**

   .. code-block:: bash

      # Download latest version
      wget https://www.seopanel.org/download/seo-panel-latest.zip

      # Or download from: https://www.seopanel.org/download/

3. **Extract New Version**

   .. code-block:: bash

      # Extract the package
      unzip seo-panel-latest.zip

      # Rename to your desired directory name
      mv seopanel-x.x.x seopanel

   Or extract locally and upload via FTP to your web server.

4. **Copy Configuration File**

   .. code-block:: bash

      # Copy your old config to new installation
      cp seopanel_old_*/config/sp-config.php seopanel/config/

      # If that file doesn't exist, copy from sample
      cp seopanel/config/sp-config-sample.php seopanel/config/sp-config.php

5. **Update Configuration Settings**

   Edit **config/sp-config.php** with your existing database credentials:

   .. code-block:: php

      <?php
      # The web path or url to access seo panel through browser.
      define('SP_WEBPATH', 'https://yourdomain.com/seopanel');

      # DB settings - Use your existing database credentials
      define('DB_NAME', 'seopanel_db');
      define('DB_USER', 'seopanel_user');
      define('DB_PASSWORD', 'your_secure_password');
      define('DB_HOST', 'localhost');

      # Database type - mysqli is the only supported driver (no PDO path exists in the codebase)
      define('DB_ENGINE', 'mysqli');
      ?>

   **Important:** Update SP_WEBPATH to use HTTPS if you have SSL enabled.

6. **Copy Custom Files and Plugins**

   .. code-block:: bash

      # Copy custom plugins
      cp -r seopanel_old_*/plugins/custom_* seopanel/plugins/

      # Copy custom themes (if any)
      cp -r seopanel_old_*/themes/custom_* seopanel/themes/

      # Copy any custom uploads or data
      cp -r seopanel_old_*/uploads/* seopanel/uploads/

7. **Set File Permissions**

   .. code-block:: bash

      # Set proper ownership (replace www-data with your web server user)
      chown -R www-data:www-data seopanel/

      # Set directory permissions
      find seopanel/ -type d -exec chmod 755 {} \;

      # Set file permissions
      find seopanel/ -type f -exec chmod 644 {} \;

      # Set tmp directory writable
      chmod 755 seopanel/tmp/

8. **Run Database Upgrade**

   .. _upgrade-wizard-screens:

   Visit the upgrade script in your web browser:

   ``https://yourdomain.com/seopanel/install/upgrade.php``

   The first screen is a requirements check, same checks and PHP/GD/
   BCMath items as the fresh installer (see :doc:`requirements`), plus
   a live **Database Connection** check against your existing
   ``config/sp-config.php`` credentials.

   .. image:: ../_static/sp_upgrade1.png

   **Click the "Upgrade to vX.X.X" button** - there's no separate
   "review changes" screen. One click runs every intermediate
   ``upgrade_vX_vY.sql`` file needed to get from your installed version
   to the current one, in a single request (can take a while across a
   large version gap). You land straight on the completion screen:

   .. image:: ../_static/sp_upgrade2.png

9. **Complete Upgrade**

   After successful database upgrade:

   .. code-block:: bash

      # Remove install directory (Critical for security!)
      rm -rf seopanel/install/

      # Or via FTP: Delete the install folder

10. **Verify Upgrade**

    - Log in to SEO Panel admin panel
    - Check **Admin Panel → About Us → Version** shows the new version
    - Test key functionality:
      - Check websites are listed correctly
      - Run a quick rank check
      - Verify reports are accessible
      - Test user permissions


Post-Upgrade Tasks
------------------

1. **Clear Cache**

   .. code-block:: bash

      # Clear application cache
      rm -rf seopanel/tmp/cache/*

2. **Test All Features**

   - Verify all plugins are working
   - Check scheduled tasks/cron jobs
   - Test API integrations (MOZ, Google, etc.)
   - Verify email notifications

3. **Update Cron Jobs**

   Check if cron job paths need updating:

   .. code-block:: bash

      # Edit crontab
      crontab -e

      # Ensure paths point to new installation
      */30 * * * * php /var/www/html/seopanel/cron.php

4. **Disable Maintenance Mode**

   Remove maintenance page and restore normal operation.

5. **Monitor for Issues**

   - Check error logs: ``seopanel/tmp/logs/``
   - Monitor server logs for any PHP errors
   - Watch for user-reported issues

6. **Keep Old Version Temporarily**

   Keep ``seopanel_old_*`` directory for 7-14 days before deleting, in case rollback is needed.


Docker Upgrade
--------------

For Docker-based installations:

1. **Backup Database**

   .. code-block:: bash

      # Backup database from Docker container
      docker exec seopanel_mysql mysqldump -u seopanel_user -pYOUR_PASSWORD seopanel_db > backup.sql

2. **Update docker-compose.yml**

   Update the SEO Panel image version or rebuild with new code:

   .. code-block:: yaml

      services:
        seopanel:
          image: php:8.1-apache  # Update PHP version if needed
          # ... rest of configuration

3. **Pull New Images**

   .. code-block:: bash

      docker-compose pull

4. **Stop Containers**

   .. code-block:: bash

      docker-compose down

5. **Update Application Files**

   .. code-block:: bash

      # Download and extract new version to mounted volume
      cd /path/to/docker/volumes/seopanel
      wget https://www.seopanel.org/download/seo-panel-latest.zip
      unzip seo-panel-latest.zip
      # Copy files to mounted directory

6. **Start Containers**

   .. code-block:: bash

      docker-compose up -d

7. **Run Upgrade Script**

   Access upgrade.php through your browser and follow the wizard.

8. **Remove Install Directory**

   .. code-block:: bash

      docker exec seopanel rm -rf /var/www/html/install


Rollback Procedure
------------------

If the upgrade fails or causes issues:

1. **Stop Web Server** (if possible)

   .. code-block:: bash

      sudo systemctl stop apache2  # or nginx

2. **Restore Database**

   .. code-block:: bash

      # Drop current database and restore backup
      mysql -u root -p -e "DROP DATABASE seopanel_db;"
      mysql -u root -p -e "CREATE DATABASE seopanel_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
      mysql -u seopanel_user -p seopanel_db < seopanel_backup_YYYYMMDD_HHMMSS.sql

3. **Restore Files**

   .. code-block:: bash

      # Remove failed upgrade
      rm -rf seopanel/

      # Restore old version
      mv seopanel_old_YYYYMMDD seopanel

4. **Restart Web Server**

   .. code-block:: bash

      sudo systemctl start apache2  # or nginx

5. **Verify Rollback**

   - Access SEO Panel and confirm it's working
   - Check that you're back to the previous version


Troubleshooting Upgrade Issues
-------------------------------

**Issue: Database upgrade fails**

- Check database user has ALTER, CREATE, DROP privileges
- Verify database connection settings in sp-config.php
- Check MySQL/PHP error logs for specific errors
- Try running upgrade.php again (it should be safe to re-run)

**Issue: White screen after upgrade**

- Enable PHP error display temporarily
- Check file permissions (644 for files, 755 for directories)
- Verify PHP version compatibility
- Check Apache/Nginx error logs

**Issue: Plugins not working**

- Deactivate and reactivate plugins
- Check plugin compatibility with new version
- Update plugins to latest versions
- Check plugin directory permissions

**Issue: Missing data after upgrade**

- This should not happen if upgrade completed successfully
- Restore from backup and try upgrade again
- Check database tables are present: ``SHOW TABLES LIKE 'seopanel_%';``

**Issue: Performance degraded after upgrade**

- Clear all caches: ``rm -rf seopanel/tmp/cache/*``
- Optimize database tables
- Check PHP memory_limit and max_execution_time
- Review new version's system requirements


Version-Specific Upgrade Notes
-------------------------------

**Upgrading from very old versions (3.x to 4.x)**

- Major version upgrades may require intermediate upgrades
- Review all changelogs between versions
- Expect longer upgrade time for database migrations
- Consider fresh install + data migration for very old versions

**PHP Version Upgrades**

If upgrading PHP version alongside SEO Panel:

- Test compatibility thoroughly
- Update PHP extensions as needed
- Review deprecated PHP functions in custom code
- Update configuration files if needed


Support Resources
-----------------

If you encounter issues during upgrade:

- Official Documentation: https://www.seopanel.org/docs/
- GitHub Issues: https://github.com/seopanel/seopanel
- Support System: Open a ticket through the official website

**Before contacting support, gather:**

- Current SEO Panel version
- Target upgrade version
- PHP version (``php -v``)
- MySQL version (``mysql -V``)
- Error messages from logs
- Steps you've already tried
