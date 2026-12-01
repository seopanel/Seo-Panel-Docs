.. title:: SEO Panel System Requirements | PHP, MySQL & Server Specifications

.. meta::
   :description: SEO Panel requires PHP 8.1 or higher, MySQL or MariaDB with the mysqli extension, Apache or Nginx web server, and CURL, GD and mbstring PHP extensions.

System Requirements
===================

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

The installer checks all of this for you automatically on its first
screen - no need to verify each item by hand before starting:

.. image:: ../_static/sp_install1.png

1. **PHP** version *>= 8.1* - the installer's own requirements check
   (:doc:`install`) blocks anything older. PHP 8.1 is the real floor: it's
   the version where ``mysqli``'s default error-reporting behaviour
   changed, and the database layer codes around that cutover specifically.
   PHP 7.4/8.0 are **not** supported despite older guides suggesting
   otherwise.

2. **Database Support**

   - MySQL or MariaDB, with the **mysqli** PHP extension - the installer only
     checks that ``mysqli_query`` exists, not a specific server version
   - **PDO MySQL is not used anywhere in the codebase** - mysqli is the
     only supported database driver, despite what some older guides claim
   - MySQL 5.7+/MariaDB 10.3+ is a reasonable practical minimum, just not one
     the installer itself enforces

3. **PHP Extensions Required**

   - **CURL** - For making HTTP requests, Ref: http://php.net/manual/en/curl.setup.php
   - **mysqli** - For database connectivity (see above - the only supported driver)
   - **GD** - Checked by the installer itself; powers report graphs (pChart), the login CAPTCHA, and images embedded in generated PDFs
   - **BCMath** - Not checked as a hard install blocker, but required for Website Analytics' GA4 reporting (the bundled Google Analytics Data API client calls ``bccomp()`` directly) - without it, GA4 reports/quick-checks fail with no visible error unless debug mode is on
   - **JSON** - For data processing (usually enabled by default)
   - **mbstring** - For multibyte string handling
   - **OpenSSL** - For secure connections

4. **Web Server**

   - Apache 2.4+ with mod_rewrite enabled (recommended)
   - Nginx 1.18+ with proper PHP-FPM configuration
   - Any web server with PHP support

5. **File Permissions**

   - Write permissions for tmp/ directory
   - Write permissions for config/ directory during installation

6. **Recommended Server Specs**

   - Memory: Minimum 256MB, Recommended 512MB or higher
   - Disk Space: Minimum 100MB for application files
   - PHP memory_limit: 128MB or higher
   - PHP max_execution_time: 300 seconds or higher for large operations

