.. title:: Reset Your Seo Panel API Key | spAPI Settings

.. meta::
   :description: How to reset your free Seo Panel (spAPI) API key if it stopped working or was exposed, register for spAPI, and enable it for SERP Checker and Search Volume.


Seo Panel API Settings
~~~~~~~~~~~~~~~~~~~~~~

New in Seo Panel 7.0.0. The hosted **Seo Panel API** (spAPI) is a free, optional alternative source for SERP and search volume data - separate from DataForSEO and Moz, and run by the Seo Panel team.

1) Go to **Admin Panel => System Settings => Seo Panel API Settings**

2) If you haven't registered yet, **Click on `Register`** - it's free and needs no credit card

   .. image:: ../_static/sp_settings_seopanel_api.png

   - **API Key** - Issued automatically once you register. **Verify connection**, **Reset API Token** and **Upgrade Token** buttons sit right next to it

   - **Email** / **Name** - The contact details used for your spAPI registration

   - **Enable for SERP Checker** - Use the Seo Panel API as a source for the Keyword Position Checker

   - **Enable for Search Volume** - Turns on the **Search Volume** column for your tracked keywords, sourced from spAPI instead of (or alongside) DataForSEO


.. _resetting-your-free-api-key:

Resetting your free (spAPI) API key
------------------------------------

If your key stopped working, was exposed, or you'd simply like a new one, you don't need to re-register - a fresh key is one click away:

1) Go to **Admin Panel => System Settings => Seo Panel API Settings** (same page as above)

2) Click the orange **Reset API Token >>** button next to the **API Key** field

3) Confirm the prompt - your **old key stops working immediately**, and the new one appears in the **API Key** field right away. There's no separate confirmation e-mail or waiting period

4) If anything else references the old key directly (a script calling the API outside of Seo Panel, for example), update it with the new key - everything inside Seo Panel itself (SERP Checker, Search Volume) switches over automatically since it always reads the current key from this page

This only resets the key itself - your registration (email, name, enabled features) stays exactly as it was. If you'd like to raise your usage limits instead of just getting a new key, use **Upgrade Token >>** next to it instead.
