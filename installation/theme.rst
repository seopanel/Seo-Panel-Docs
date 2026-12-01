.. title:: SEO Panel Theme Installation & Upgrade Guide

.. meta::
   :description: How to install, activate and upgrade SEO Panel themes — covers FTP and SSH upload methods, Theme Manager activation, customisation tips and troubleshooting.

Theme Management
================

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

   - Only install themes from trusted sources
   - Always backup your database before installing new themes
   - Check theme compatibility with your SEO Panel version
   - Preview themes before activating on production sites


Theme Installation Process
--------------------------

Themes Manager has its own **Upload Theme** button - a drag-and-drop zip
upload, no FTP/SSH access needed. That's the recommended method below;
manual FTP/SSH upload is still covered afterward as an alternative.


.. _theme-installation-steps:

Recommended: Upload Theme (No FTP Needed)
--------------------------------------------

1. **Download Theme**

   Download the theme from the official SEO Panel themes repository:

   https://www.seopanel.org/themes/

   Save the theme ZIP file to your local computer - leave it zipped,
   do **not** extract it first.

2. **Upload the Zip**

   Go to **Admin Panel => Themes Manager => Themes Manager** and click
   **Upload Theme** (also reachable directly from the sidebar).

   .. image:: ../_static/sp_theme_upload.png

   Drag the zip onto the drop zone, or click to browse. This same form
   handles both a brand-new theme and upgrading an existing one of the
   same folder name - uploading over an already-installed theme
   re-parses its ``theme.xml`` and updates it in place instead of
   erroring out.

3. **Access Theme Manager**

   The new theme now appears in the themes list.

   .. image:: ../_static/sp_theme_manager1.png

4. **Activate Theme**

   - Locate the theme in the list
   - Click **"Activate"** button
   - Wait for confirmation message
   - The theme status will change to "Active"

5. **Test Theme Functionality**

   Thoroughly test the new theme:

   - Check all pages render correctly
   - Test navigation menus
   - Verify mobile responsiveness
   - Check browser compatibility (Chrome, Firefox, Safari, Edge)
   - Test form submissions

6. **Clear Browser Cache**

   .. code-block:: bash

      # Clear server-side cache
      rm -rf /var/www/html/seopanel/tmp/cache/*

   Also clear browser cache (Ctrl+Shift+Delete) to see changes.


Alternative: Manual FTP/SSH Installation
--------------------------------------------

Use this if your server's PHP ``upload_max_filesize``/``post_max_size``
is too small for the zip upload above, or you prefer a CLI workflow.

1. **Extract Theme Archive**

   .. code-block:: bash

      # Extract the theme ZIP file
      unzip theme-name.zip

      # This will create a theme folder matching its own name, e.g., 'business'

2. **Upload Theme Files**

   Upload the extracted theme folder to the ``/themes/`` directory:

   **Via FTP:**
   - Connect to your server via FTP
   - Navigate to ``/seopanel/themes/``
   - Upload the entire theme folder

   **Via SSH:**

   .. code-block:: bash

      # Copy theme to themes directory
      cp -r business /var/www/html/seopanel/themes/

      # Set proper permissions
      chown -R www-data:www-data /var/www/html/seopanel/themes/business
      find /var/www/html/seopanel/themes/business -type d -exec chmod 755 {} \;
      find /var/www/html/seopanel/themes/business -type f -exec chmod 644 {} \;

3. **Verify Theme Files**

   Ensure the theme directory structure is correct - this is what the
   Themes Manager actually requires, not a WordPress-style
   ``theme.php``/``header.php``/``footer.php`` set some older guides
   describe:

   .. code-block:: text

      seopanel/
      └── themes/
          └── business/
              ├── theme.xml         # Required - name/version/author/description, parsed on install/upgrade
              ├── css/              # Stylesheets
              ├── images/           # Theme images
              └── views/            # .ctp.php view templates, one subfolder per controller

   .. code-block:: xml

      <!-- theme.xml -->
      <?xml version="1.0" encoding="UTF-8"?>
      <theme>
          <author>Your Name</author>
          <name>My Custom Theme</name>
          <description>A custom theme for SEO Panel</description>
          <version>1.0.0</version>
          <website>https://example.com</website>
      </theme>

4. **Access Theme Manager**

   Go to **Admin Panel => Themes Manager**

   The new theme should appear in the themes list the same way it would
   after an upload (step 3 of the Upload Theme method above).

5. **Activate and test** as in steps 4-6 above.


Theme Upgrade Steps
~~~~~~~~~~~~~~~~~~~

.. admonition:: Critical

   - Always backup your theme customizations before upgrading
   - Document any custom CSS or template modifications
   - Test theme upgrades on staging environment first
   - Keep old theme folder as backup for 7-14 days


Theme Upgrade Process
---------------------

Uploading a new version's zip through the same **Upload Theme** form
used for installation (above) *is* the upgrade process: if a theme of
that same folder name is already registered, the upload replaces its
files and re-parses ``theme.xml`` for the new version in one step.

1. **Download the new version**

   https://www.seopanel.org/themes/

2. **Switch to the default theme temporarily** (recommended)

   Go to **Admin Panel => Themes Manager** and activate another theme
   before upgrading, so the site has something working while the active
   theme's files are mid-replace.

3. **Upload it the same way as a fresh install**

   **Admin Panel => Themes Manager => Upload Theme**, drop the new zip.

4. **Reactivate and verify**

   - Click **"Activate"** on the upgraded theme
   - Clear cache: ``rm -rf seopanel/tmp/cache/*``
   - Test all pages, responsive layout, and any custom features


.. _theme-upgrade-steps:

Alternative: Manual FTP/SSH Upgrade (With Custom Changes to Preserve)
--------------------------------------------------------------------------

Use this if you've directly modified the theme's own files (custom CSS,
edited ``.ctp.php`` views) and need to merge those changes into the new
version rather than simply overwriting them - a zip upload alone would
replace your customizations.

1. **Check Current Version**

   Go to **Admin Panel => Themes Manager**

   Note the current version of your active theme.

2. **Backup Current Theme**

   .. code-block:: bash

      # Create timestamped backup of current theme
      cd /var/www/html/seopanel/themes/
      cp -r business business_backup_$(date +%Y%m%d_%H%M%S)

      # Or via FTP: Download the theme folder

3. **Document Custom Changes**

   Create a list of any custom modifications:

   - Custom CSS in css/
   - Modified .ctp.php view files
   - Custom images or logos

4. **Download New Version**

   Download the latest theme version from:

   https://www.seopanel.org/themes/

5. **Switch to Default Theme** (Recommended)

   Go to **Admin Panel => Themes Manager**

   Activate the default theme temporarily to avoid issues during upgrade.

6. **Replace Theme Files**

   **Via FTP:**
   - Delete the old theme folder (after backing up!)
   - Upload the new theme folder

   **Via SSH:**

   .. code-block:: bash

      # Remove old theme (backup already created)
      rm -rf /var/www/html/seopanel/themes/business

      # Extract and copy new version
      unzip business-new.zip
      cp -r business /var/www/html/seopanel/themes/

      # Set proper permissions
      chown -R www-data:www-data /var/www/html/seopanel/themes/business
      find /var/www/html/seopanel/themes/business -type d -exec chmod 755 {} \;
      find /var/www/html/seopanel/themes/business -type f -exec chmod 644 {} \;

7. **Reapply Customizations**

   Carefully merge your custom changes:

   .. code-block:: bash

      # Review differences between old and new
      diff -r business_backup_* business/

      # Manually merge custom changes into new theme
      # DO NOT simply copy old files over new ones!

8. **Pick Up the New Version in Theme Manager** (If Required)

   Go to **Admin Panel => Themes Manager**

   - Find the upgraded theme
   - Select **"Upgrade"** from the action dropdown - this re-parses
     ``theme.xml`` for the files you just replaced by hand (the zip
     upload path above does this automatically; manual FTP/SSH doesn't)
   - Wait for completion

9. **Reactivate Theme**

   - Click **"Activate"** on the upgraded theme
   - Clear cache: ``rm -rf seopanel/tmp/cache/*``
   - Refresh browser cache

11. **Verify Upgrade**

   - Test all pages thoroughly
   - Check responsive design on mobile devices
   - Verify custom features still work
   - Test in multiple browsers
   - Review logs for any errors


Theme Compatibility Check
-------------------------

Before installing or upgrading themes:

1. **Check SEO Panel Version**

   View your SEO Panel version in the dashboard.

2. **Review Theme Requirements**

   Check the theme's readme.txt for:

   - Minimum SEO Panel version
   - PHP version requirements
   - Browser compatibility
   - Required features or plugins

3. **Check Browser Support**

   Ensure the theme supports:

   - Chrome (latest 2 versions)
   - Firefox (latest 2 versions)
   - Safari (latest 2 versions)
   - Edge (latest 2 versions)
   - Mobile browsers

4. **Test Responsive Design**

   Preview theme on various screen sizes:

   - Desktop (1920px, 1366px, 1024px)
   - Tablet (768px, 1024px)
   - Mobile (375px, 414px, 360px)


Theme Customization Best Practices
-----------------------------------

**Child Themes (Advanced)**

For extensive customizations, consider creating a child theme:

.. code-block:: text

   seopanel/
   └── themes/
       ├── parent-theme/          # Original theme
       └── parent-theme-child/    # Your customizations

**Custom CSS**

Add custom CSS without modifying theme files:

.. code-block:: css

   /* Create custom.css in theme folder */
   /* Add your custom styles here */

   .custom-header {
       background-color: #your-color;
   }

**Version Control**

Track theme customizations with Git:

.. code-block:: bash

   cd /var/www/html/seopanel/themes/your-theme
   git init
   git add .
   git commit -m "Initial theme customization"


Troubleshooting Theme Issues
-----------------------------

**Issue: Theme doesn't appear in Theme Manager**

- Check the theme folder is in ``/themes/`` directory
- Verify the theme has a valid ``theme.xml`` file
- Check file permissions (755 for directories, 644 for files)
- Review error logs: ``seopanel/tmp/logs/``

**Issue: Theme activation fails**

- Check if theme is compatible with SEO Panel version
- Verify all required theme files are present
- Check PHP error logs for specific errors
- Try activating default theme first

**Issue: Broken layout after theme activation**

- Clear browser cache (Ctrl+Shift+Delete)
- Clear server cache: ``rm -rf seopanel/tmp/cache/*``
- Check CSS file is loading (view page source)
- Verify file permissions on CSS files
- Check for JavaScript errors in browser console

**Issue: Theme looks different than preview**

- Clear all caches (browser and server)
- Check if custom CSS is interfering
- Verify all theme files uploaded correctly
- Compare file sizes with original download
- Check for missing images or assets

**Issue: Mobile responsive issues**

- Test with browser developer tools
- Check viewport meta tag in theme header
- Verify media queries in CSS
- Test on actual mobile devices
- Check for JavaScript conflicts

**Issue: Theme performance is slow**

- Optimize images (compress, use appropriate formats)
- Minimize CSS and JavaScript files
- Enable browser caching
- Remove unused CSS/JS
- Consider using a CDN for assets


Theme Security Best Practices
------------------------------

.. admonition:: Security Checklist

   - ✓ Only install themes from official SEO Panel repository
   - ✓ Verify theme developer/author reputation
   - ✓ Read theme reviews before installation
   - ✓ Keep themes updated to latest versions
   - ✓ Remove unused themes completely
   - ✓ Review theme code for suspicious functions
   - ✓ Check for hardcoded external links
   - ✓ Validate theme doesn't load external resources
   - ✓ Backup before installing or upgrading themes
   - ✓ Test themes in staging environment first


Theme Optimization Tips
-----------------------

**Performance:**

- Use optimized images (WebP format when possible)
- Minimize HTTP requests
- Combine and minify CSS/JS files
- Use lazy loading for images
- Enable GZIP compression

**Accessibility:**

- Ensure proper color contrast ratios
- Use semantic HTML elements
- Add ARIA labels where needed
- Test with screen readers
- Ensure keyboard navigation works

**SEO:**

- Use proper heading hierarchy (H1, H2, H3)
- Include schema markup
- Optimize meta tags
- Ensure fast page load times
- Make theme mobile-friendly

**Maintenance:**

- Document all customizations
- Keep themes updated regularly
- Remove unused theme assets
- Monitor theme performance
- Test after each update


Theme Resources
---------------

- **Official Theme Repository:** https://www.seopanel.org/themes/
- **Theme Documentation:** Available in each theme's readme.txt
- **GitHub Issues:** https://github.com/seopanel/seopanel/issues
- **Support System:** Open tickets through official website

**Themes bundled with SEO Panel:**

- **Classic** - the original, default SEO Panel theme
- **Business** - a professional theme with a navy and gold colour scheme
- **Simple** - a stripped-down theme kept in sync with Classic's feature
  set at each release

See :doc:`../themes/classic`, :doc:`../themes/business` and
:doc:`../themes/simple` for more on each one.


Custom Theme Development
------------------------

For developers wanting to create custom themes - based directly on the
Classic theme's own real layout, not a WordPress-style
theme.php/header.php/footer.php convention:

**Basic Theme Structure:**

.. code-block:: text

   mytheme/
   ├── theme.xml           # Required - name/version/author/description
   ├── css/                # Stylesheets
   ├── images/             # Theme images
   └── views/
       ├── layout/
       │   └── default.ctp.php     # The shared page shell every view renders into
       ├── common/                  # Shared partials (menus, header bits)
       ├── home.ctp.php             # One .ctp.php (or subfolder of them)
       │   ...                      # per controller - dashboard/, keyword/,
       │   ...                      # website/, settings/, etc.

   A theme only needs views for the controllers it actually overrides -
   see an existing theme (``themes/classic``, ``themes/business`` or
   ``themes/simple``) for the full real list.

**Theme Configuration (theme.xml):**

.. code-block:: xml

   <?xml version="1.0" encoding="UTF-8"?>
   <theme>
       <author>Your Name</author>
       <name>My Custom Theme</name>
       <description>A custom theme for SEO Panel</description>
       <version>1.0.0</version>
       <website>https://example.com</website>
   </theme>

**Development Best Practices:**

- Follow SEO Panel coding standards
- Use proper PHP templating
- Implement responsive design
- Test cross-browser compatibility
- Document all custom functions
- Include theme preview screenshot
- Provide detailed readme.txt
