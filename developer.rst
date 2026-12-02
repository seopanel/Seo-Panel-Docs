.. title:: SEO Panel Developer Guide | Build Plugins & Themes

.. meta::
   :description: Guide for Seo panel developers to create new plugins or themes for seo panel. Functions and features explained with code samples and test seo panel plugin.


Developer Guide
===============

.. raw:: html

   <div style="background: linear-gradient(135deg, #164e63 0%, #0e7490 50%, #22d3ee 100%); border-radius: 10px; padding: 26px 28px; margin: 16px 0 28px 0; box-shadow: 0 4px 18px rgba(14,116,144,0.3);">
     <div style="color: #fff; font-size: 22px; font-weight: 700; line-height: 1.3; margin-bottom: 8px;">Extend SEO Panel with your own code</div>
     <div style="color: rgba(255,255,255,0.9); font-size: 14.5px; line-height: 1.55; max-width: 720px;">Build a new plugin to add a feature, or a new theme to change the look - both integrate with SEO Panel the same way the bundled ones do, and can be published through the SEO Panel repository for others to use.</div>
   </div>

   <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(230px, 1fr)); gap: 14px; margin: 24px 0;">

     <a href="development/plugin.html" style="display: block; text-decoration: none; color: inherit; border: 1px solid #e2e8f0; border-left: 4px solid #0e7490; border-radius: 8px; padding: 18px; transition: box-shadow 0.15s, border-color 0.15s;" onmouseover="this.style.boxShadow='0 4px 14px rgba(0,0,0,0.08)'; this.style.borderColor='#67e8f9';" onmouseout="this.style.boxShadow='none'; this.style.borderColor='#e2e8f0';">
       <div style="font-weight: 700; font-size: 15px; color: #164e63; margin-bottom: 6px;">Plugin Development Guide</div>
       <div style="font-size: 13px; color: #475569; line-height: 1.5;">File structure, controller/view conventions, AJAX helper functions, plugin constants and database access.</div>
     </a>

     <a href="development/theme.html" style="display: block; text-decoration: none; color: inherit; border: 1px solid #e2e8f0; border-left: 4px solid #1976d2; border-radius: 8px; padding: 18px; transition: box-shadow 0.15s, border-color 0.15s;" onmouseover="this.style.boxShadow='0 4px 14px rgba(0,0,0,0.08)'; this.style.borderColor='#64b5f6';" onmouseout="this.style.boxShadow='none'; this.style.borderColor='#e2e8f0';">
       <div style="font-weight: 700; font-size: 15px; color: #1e3a5f; margin-bottom: 6px;">Theme Development Guide</div>
       <div style="font-size: 13px; color: #475569; line-height: 1.5;">Folder structure and the theme.xml metadata file needed to build a custom SEO Panel theme.</div>
     </a>

   </div>

.. toctree::
   :hidden:

   development/plugin
   development/theme
