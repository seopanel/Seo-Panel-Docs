.. title:: SEO Panel Documentation | Installation, User Guide & Developer Guide

.. meta::
   :description: Seo Panel Documentation with Installation tutorials, User Guide, Support Sytem Details, Developer Guide for plugins and themes.

.. Seo Panel Docs documentation master file, created by
   sphinx-quickstart on Mon Jun  8 00:36:28 2015.
   You can adapt this file completely to your liking, but it should at least
   contain the root `toctree` directive.


SEO Panel Documentation
=======================

.. raw:: html

   <style>
     .sp-home-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 14px; margin: 24px 0; }
     @media (max-width: 900px) { .sp-home-grid { grid-template-columns: repeat(2, 1fr); } }
     @media (max-width: 480px) { .sp-home-grid { grid-template-columns: 1fr; } }
   </style>

   <div style="background: linear-gradient(135deg, #14532d 0%, #15803d 50%, #22c55e 100%); border-radius: 10px; padding: 26px 28px; margin: 16px 0 28px 0; box-shadow: 0 4px 18px rgba(21,128,61,0.3);">
     <div style="color: #fff; font-size: 22px; font-weight: 700; line-height: 1.3; margin-bottom: 8px;">Everything you need to run SEO Panel</div>
     <div style="color: rgba(255,255,255,0.9); font-size: 14.5px; line-height: 1.55; max-width: 720px;">Install and upgrade, learn the built-in tools, add plugins and themes, automate with the API, or build your own extension - it's all here.</div>
   </div>

   <div class="sp-home-grid">

     <a href="installation.html" style="display: block; text-decoration: none; color: inherit; border: 1px solid #e2e8f0; border-left: 4px solid #15803d; border-radius: 8px; padding: 18px; transition: box-shadow 0.15s, border-color 0.15s;" onmouseover="this.style.boxShadow='0 4px 14px rgba(0,0,0,0.08)'; this.style.borderColor='#4ade80';" onmouseout="this.style.boxShadow='none'; this.style.borderColor='#e2e8f0';">
       <div style="font-weight: 700; font-size: 15px; color: #14532d; margin-bottom: 6px;">Installation Guide</div>
       <div style="font-size: 13px; color: #475569; line-height: 1.5;">Install and upgrade SEO Panel itself, plus plugins and themes.</div>
     </a>

     <a href="usage.html" style="display: block; text-decoration: none; color: inherit; border: 1px solid #e2e8f0; border-left: 4px solid #0e7490; border-radius: 8px; padding: 18px; transition: box-shadow 0.15s, border-color 0.15s;" onmouseover="this.style.boxShadow='0 4px 14px rgba(0,0,0,0.08)'; this.style.borderColor='#67e8f9';" onmouseout="this.style.boxShadow='none'; this.style.borderColor='#e2e8f0';">
       <div style="font-weight: 700; font-size: 15px; color: #164e63; margin-bottom: 6px;">User Guide</div>
       <div style="font-size: 13px; color: #475569; line-height: 1.5;">Websites, keywords, reports and scheduling - the built-in tools.</div>
     </a>

     <a href="plugins.html" style="display: block; text-decoration: none; color: inherit; border: 1px solid #e2e8f0; border-left: 4px solid #0e7490; border-radius: 8px; padding: 18px; transition: box-shadow 0.15s, border-color 0.15s;" onmouseover="this.style.boxShadow='0 4px 14px rgba(0,0,0,0.08)'; this.style.borderColor='#67e8f9';" onmouseout="this.style.boxShadow='none'; this.style.borderColor='#e2e8f0';">
       <div style="font-weight: 700; font-size: 15px; color: #164e63; margin-bottom: 6px;">Plugins</div>
       <div style="font-size: 13px; color: #475569; line-height: 1.5;">Link building, content, social, monetization and more - every official plugin.</div>
     </a>

     <a href="themes.html" style="display: block; text-decoration: none; color: inherit; border: 1px solid #e2e8f0; border-left: 4px solid #d4af37; border-radius: 8px; padding: 18px; transition: box-shadow 0.15s, border-color 0.15s;" onmouseover="this.style.boxShadow='0 4px 14px rgba(0,0,0,0.08)'; this.style.borderColor='#f4d03f';" onmouseout="this.style.boxShadow='none'; this.style.borderColor='#e2e8f0';">
       <div style="font-weight: 700; font-size: 15px; color: #1a1a2e; margin-bottom: 6px;">Themes</div>
       <div style="font-size: 13px; color: #475569; line-height: 1.5;">Classic, Business and Simple - change the look without touching your data.</div>
     </a>

     <a href="api.html" style="display: block; text-decoration: none; color: inherit; border: 1px solid #e2e8f0; border-left: 4px solid #1976d2; border-radius: 8px; padding: 18px; transition: box-shadow 0.15s, border-color 0.15s;" onmouseover="this.style.boxShadow='0 4px 14px rgba(0,0,0,0.08)'; this.style.borderColor='#64b5f6';" onmouseout="this.style.boxShadow='none'; this.style.borderColor='#e2e8f0';">
       <div style="font-weight: 700; font-size: 15px; color: #1e3a5f; margin-bottom: 6px;">API</div>
       <div style="font-size: 13px; color: #475569; line-height: 1.5;">Manage websites, keywords, users and more from external scripts.</div>
     </a>

     <a href="developer.html" style="display: block; text-decoration: none; color: inherit; border: 1px solid #e2e8f0; border-left: 4px solid #0e7490; border-radius: 8px; padding: 18px; transition: box-shadow 0.15s, border-color 0.15s;" onmouseover="this.style.boxShadow='0 4px 14px rgba(0,0,0,0.08)'; this.style.borderColor='#67e8f9';" onmouseout="this.style.boxShadow='none'; this.style.borderColor='#e2e8f0';">
       <div style="font-weight: 700; font-size: 15px; color: #164e63; margin-bottom: 6px;">Developer Guide</div>
       <div style="font-size: 13px; color: #475569; line-height: 1.5;">Build your own plugin or theme and publish it to the repository.</div>
     </a>

     <a href="support.html" style="display: block; text-decoration: none; color: inherit; border: 1px solid #e2e8f0; border-left: 4px solid #15803d; border-radius: 8px; padding: 18px; transition: box-shadow 0.15s, border-color 0.15s;" onmouseover="this.style.boxShadow='0 4px 14px rgba(0,0,0,0.08)'; this.style.borderColor='#4ade80';" onmouseout="this.style.boxShadow='none'; this.style.borderColor='#e2e8f0';">
       <div style="font-weight: 700; font-size: 15px; color: #14532d; margin-bottom: 6px;">Support</div>
       <div style="font-size: 13px; color: #475569; line-height: 1.5;">GitHub, issue tracker, contact and the blog.</div>
     </a>

   </div>

The latest version of this guide is always available at https://www.seopanel.org/docs/ - a live demo of SEO Panel itself is at https://www.seopanel.org/demopanel/.

.. toctree::
   :hidden:

   installation
   usage
   plugins
   themes
   api
   developer
   support
