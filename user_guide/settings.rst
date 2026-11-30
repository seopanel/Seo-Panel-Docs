.. title:: System Settings | Time Zone, Company Info & General Configuration

.. meta::
   :description: Configure Seo Panel's general system settings - title, time zone, company name, country, GDPR consent banner, and sample API data mode.


Settings
~~~~~~~~

~~~~~~~~~~~~~~~
System Settings
~~~~~~~~~~~~~~~

Next step is to update system settings according to your environment.

1) Go to **Admin Panel => System Settings=> System Settings**

2) Enter details as following screen shot

   .. image:: ../_static/sp_settings1.png

   - **Seo Panel Title** - The title of your seo panel installation *Eg:* Smith's seo panel

   - **Seo Panel Description** - The meta description of your seo panel installation

   - **Seo Panel Keywords** - The meta keywords of your seo panel installation

   - **Number of entries per page** - The max number of entries to start pagination(Default value is '10')

   - **User registration interface** - Enable / Disable users to register in your seo panel

   - **Default Language** - The default language of your seo panel

   - **Time Zone** - Your timezone to see reports in your time

   - **Company Name** - The name of your company

   - **Currency** - Currency used in seo panel transactions

   - **Country** - Your company's country

   - **Use Sample API Data** - Serve canned sample data for paid APIs (Moz, DataForSEO, Google) instead of making real calls - saves API credits while testing or demoing Seo Panel

   - **Enable GDPR/RGPD Cookie Consent Banner** - Show a cookie-consent banner to visitors of your Seo Panel install

   - **Show feature tour to new users** - Whether the guided Setup Tour appears for newly created users

   SMTP mail settings have their own page - see :doc:`mail_settings`.


~~~~~~~~
See also
~~~~~~~~

Each of the other **Admin Panel => System Settings** tabs now has its own dedicated page:

- :doc:`moz_settings` - Moz API token for Domain Authority, Page Authority and Spam Score
- :doc:`google_settings` - Google API key, OAuth2 credentials, reCAPTCHA and Analytics tracking code
- :doc:`dataforseo_settings` - DataForSEO account for Backlinks, Reviews, SERP and Search Volume
- :doc:`seopanel_api_settings` - the free Seo Panel API (spAPI), including how to reset your key
- :doc:`local_ai_settings` - connect a local Ollama instance for AI summary buttons
- :doc:`mail_settings` - SMTP/SendGrid mail delivery and the test email tool
- :doc:`audit_log` - a read-only record of security-relevant admin actions
