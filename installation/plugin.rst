.. title:: SEO Panel Plugin Installation & Upgrade Guide

.. meta::
   :description: How to install, activate and upgrade SEO Panel plugins — covers FTP and SSH upload methods, Plugin Manager activation, compatibility checks and troubleshooting.

Plugin Management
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

.. admonition:: Important

   - Only install plugins from trusted sources
   - Always backup your database before installing new plugins
   - Check plugin compatibility with your SEO Panel version
   - Review plugin permissions and requirements


Plugin Installation Process
---------------------------

Seo Plugins Manager has its own **Upload Plugin** button - a drag-and-drop
zip upload, no FTP/SSH access needed. That's the recommended method below;
manual FTP/SSH upload (for servers that block large uploads, or CLI-based
workflows) is still covered afterward as an alternative.


.. _plugin-installation-steps:

Recommended: Upload Plugin (No FTP Needed)
-------------------------------------------

1. **Download Plugin**

   Download the plugin from the official SEO Panel plugins repository:

   https://www.seopanel.org/plugins/

   Save the plugin ZIP file to your local computer - leave it zipped,
   do **not** extract it first.

2. **Upload the Zip**

   Go to **Admin Panel => Seo Plugins Manager => Seo Plugins Manager**
   and click **Upload Plugin** (also reachable directly from the sidebar).

   .. image:: ../_static/sp_plugin_upload.png

   Drag the zip onto the drop zone, or click to browse. This same form
   handles both a brand-new plugin and upgrading an existing one of the
   same name - if a plugin with that folder name is already installed,
   uploading replaces it in place and re-parses its version instead of
   erroring out.

3. **Access Plugin Manager**

   The new plugin now appears in the plugins list.

   .. image:: ../_static/sp_plugin_manager1.png

4. **Activate Plugin**

   - Locate the plugin in the list
   - Click **"Activate"** button
   - Wait for confirmation message
   - The plugin status will change to "Active"

5. **Configure Plugin**

   After activation, access the plugin from **"Plugins"** in the top
   navigation and configure its settings (shown here is the bundled Meta
   Tag Generator plugin's own settings screen, reached the same way):

   .. image:: ../_static/sp_meta_tag_generator.png

6. **Test Plugin Functionality**

   - Run a test operation with the plugin
   - Check for any error messages
   - Verify results are displayed correctly


Alternative: Manual FTP/SSH Installation
------------------------------------------

Use this if your server's PHP ``upload_max_filesize``/``post_max_size``
is too small for the zip upload above, or you prefer a CLI workflow.

1. **Extract Plugin Archive**

   .. code-block:: bash

      # Extract the plugin ZIP file
      unzip plugin-name.zip

      # This will create a plugin folder, e.g., 'link-diagnosis'

2. **Upload Plugin Files**

   Upload the extracted plugin folder to the ``/plugins/`` directory:

   **Via FTP:**
   - Connect to your server via FTP
   - Navigate to ``/seopanel/plugins/``
   - Upload the entire plugin folder (e.g., ``link-diagnosis``)

   **Via SSH:**

   .. code-block:: bash

      # Copy plugin to plugins directory
      cp -r link-diagnosis /var/www/html/seopanel/plugins/

      # Set proper permissions
      chown -R www-data:www-data /var/www/html/seopanel/plugins/link-diagnosis
      find /var/www/html/seopanel/plugins/link-diagnosis -type d -exec chmod 755 {} \;
      find /var/www/html/seopanel/plugins/link-diagnosis -type f -exec chmod 644 {} \;

3. **Verify Plugin Files**

   Ensure the plugin directory structure is correct:

   .. code-block:: text

      seopanel/
      └── plugins/
          └── link-diagnosis/
              ├── link-diagnosis.ctrl.php   # Main controller - {PluginName}.ctrl.php, required
              ├── plugin.xml                 # Name/version/author metadata, required
              ├── conf.php                   # Plugin-specific config constants, optional
              ├── views/  (or themes/{theme}/views/)  # .ctp.php view files
              └── [other files]

   ``{PluginName}.ctrl.php`` and ``plugin.xml`` are what the Plugin
   Manager actually requires - there's no single ``plugin.php``/
   ``install.php`` pair like some older guides describe. ``conf.php``
   and a per-theme ``views/`` split are common but not universal - the
   bundled Meta Tag Generator plugin, for example, skips ``conf.php``
   entirely and keeps a single flat ``views/`` folder.

4. **Access Plugin Manager**

   Go to **Admin Panel => Seo Plugins Manager**

   The new plugin should appear in the plugins list the same way it
   would after an upload (step 3 of the Upload Plugin method above).

5. **Activate and configure** as in steps 4-6 above.


Plugin Upgrade Steps
~~~~~~~~~~~~~~~~~~~~

.. admonition:: Critical

   - Always backup your database before upgrading plugins
   - Check the plugin changelog for breaking changes
   - Test plugin upgrades on staging environment first
   - Deactivate plugin before upgrading if experiencing issues


Plugin Upgrade Process
----------------------

Uploading a new version's zip through the same **Upload Plugin** form
used for installation (above) *is* the upgrade process: if a plugin of
that same folder name is already registered, the upload replaces its
files, re-parses ``plugin.xml`` for the new version, **and automatically
runs its ``upgrade.sql``** against the database in one step - no backup/
replace dance needed for the common case.

1. **Download the new version**

   https://www.seopanel.org/plugins/

2. **Upload it the same way as a fresh install**

   **Admin Panel => Seo Plugins Manager => Upload Plugin**, drop the new
   zip. The success message tells you which version you upgraded from/to.

3. **Verify**

   - Check the version number in Plugin Manager
   - Test all plugin features
   - Review logs for any errors


.. _plugin-upgrade-steps:

Alternative: Manual FTP/SSH Upgrade
--------------------------------------

Use this if you replaced the plugin's files by FTP/SSH instead of
uploading a zip - the files are already in place, but the database
migration (if the plugin ships one) hasn't run yet.

1. **Check Current Version**

   Go to **Admin Panel => Seo Plugins Manager**

   Note the current version of the plugin you want to upgrade.

2. **Backup Plugin Data** (If Applicable)

   Some plugins store configuration or data:

   .. code-block:: bash

      # Backup plugin database tables (if any)
      mysqldump -u seopanel_user -p seopanel_db plugin_table_name > plugin_backup.sql

3. **Backup Current Plugin**

   .. code-block:: bash

      # Backup the current plugin folder
      cp -r /var/www/html/seopanel/plugins/link-diagnosis \
            /var/www/html/seopanel/plugins/link-diagnosis_backup_$(date +%Y%m%d)

      # Or via FTP: Download the plugin folder to your computer

4. **Download New Version**

   Download the latest plugin version from:

   https://www.seopanel.org/plugins/

5. **Deactivate Plugin** (Optional but Recommended)

   Go to **Admin Panel => Seo Plugins Manager**

   Deactivate the plugin before replacing files.

6. **Replace Plugin Files**

   **Via FTP:**
   - Delete the old plugin folder (after backing up!)
   - Upload the new plugin folder

   **Via SSH:**

   .. code-block:: bash

      # Remove old plugin (backup already created)
      rm -rf /var/www/html/seopanel/plugins/link-diagnosis

      # Extract and copy new version
      unzip link-diagnosis-new.zip
      cp -r link-diagnosis /var/www/html/seopanel/plugins/

      # Set proper permissions
      chown -R www-data:www-data /var/www/html/seopanel/plugins/link-diagnosis
      find /var/www/html/seopanel/plugins/link-diagnosis -type d -exec chmod 755 {} \;
      find /var/www/html/seopanel/plugins/link-diagnosis -type f -exec chmod 644 {} \;

7. **Run Database Upgrade** (If Required)

   Go to **Admin Panel => Seo Plugins Manager**

   - Find the upgraded plugin
   - Select **"Upgrade"** from the action dropdown
   - Confirm to run database updates
   - Wait for completion

8. **Reactivate Plugin**

   If you deactivated the plugin:

   - Click **"Activate"** to enable it again
   - Reconfigure settings if needed

9. **Verify Upgrade**

   - Check version number in Plugin Manager
   - Test all plugin features
   - Review logs for any errors


Plugin Compatibility Check
--------------------------

Before installing or upgrading plugins, verify compatibility:

1. **Check SEO Panel Version**

   View your SEO Panel version in the dashboard footer.

2. **Review Plugin Requirements**

   Check the plugin's readme.txt or documentation for:

   - Minimum SEO Panel version
   - PHP version requirements
   - Required PHP extensions
   - Database requirements

3. **Test in Staging** (Recommended)

   If possible, test the plugin in a staging environment first.


Troubleshooting Plugin Issues
------------------------------

**Issue: Plugin doesn't appear in Plugin Manager**

- Check the plugin folder is in ``/plugins/`` directory
- Verify the plugin has a valid ``plugin.xml`` and a ``{PluginName}.ctrl.php`` matching the folder name
- Check file permissions (755 for directories, 644 for files)
- Review error logs: ``seopanel/tmp/logs/``

**Issue: Plugin activation fails**

- Check database connectivity
- Verify the plugin's ``database.sql`` (if it ships one) ran without error
- Check PHP error logs for specific errors
- Ensure database user has CREATE/ALTER permissions

**Issue: Plugin causes errors after activation**

- Deactivate the plugin immediately
- Check PHP version compatibility
- Review plugin changelog for known issues
- Check for conflicting plugins
- Enable PHP error display to see specific errors

**Issue: Plugin not working after upgrade**

- Clear SEO Panel cache: ``rm -rf seopanel/tmp/cache/*``
- Deactivate and reactivate the plugin
- Check if database upgrade completed successfully
- Review new plugin requirements
- Restore backup and try again if needed

**Issue: White screen after plugin installation**

- Access server via SSH/FTP
- Remove the problematic plugin folder
- Clear cache and restart web server
- Check Apache/Nginx error logs
- Restore from backup if needed


Plugin Security Best Practices
-------------------------------

.. admonition:: Security Checklist

   - ✓ Only install plugins from official SEO Panel repository
   - ✓ Verify plugin developer/author reputation
   - ✓ Read plugin reviews and ratings before installation
   - ✓ Keep plugins updated to latest versions
   - ✓ Remove unused or inactive plugins completely
   - ✓ Review plugin permissions and file access
   - ✓ Monitor plugin activity in logs
   - ✓ Use staging environment for testing new plugins
   - ✓ Backup before installing or upgrading plugins
   - ✓ Check for plugin vulnerabilities before installation


Plugin Management Tips
----------------------

**Regular Maintenance:**

- Review installed plugins quarterly
- Remove plugins that are no longer needed
- Keep all plugins updated to latest versions
- Monitor plugin performance impact
- Check for abandoned or unmaintained plugins

**Performance Optimization:**

- Disable plugins not actively being used
- Monitor plugin memory usage
- Check plugin impact on page load times
- Review plugin database queries for efficiency

**Backup Strategy:**

- Include plugins in regular backup routine
- Document plugin configurations
- Keep copies of plugin settings
- Test plugin restoration procedures


Plugin Resources
----------------

- **Official Plugin Repository:** https://www.seopanel.org/plugins/
- **Plugin Documentation:** Available in each plugin's readme.txt
- **GitHub Issues:** https://github.com/seopanel/seopanel/issues
- **Support System:** Open tickets through official website

**Popular SEO Panel Plugins:**

- Link Diagnosis - Analyze backlink quality
- Social Bookmarker - Submit to social bookmarking sites
- Directory Importer - Import web directory lists
- Blog Community - Automated blog discovery and comment submission
- SEO Panel Customizer - Customize panel appearance
