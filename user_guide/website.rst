.. title:: Website Manager | Google Analytics Linking & White-Label Client Report Links

.. meta::
   :description: Add and manage every website tracked in Seo Panel, link a Google Analytics property, generate a branded no-login Client Report Link, and bulk-import websites via CSV.


Website Management
~~~~~~~~~~~~~~~~~~~~~

~~~~~~~~~~~~~~~
Website Manager
~~~~~~~~~~~~~~~

The list of every website added to this Seo Panel install.

1) Go to **Admin Panel => Website Manager**

   .. image:: ../_static/sp_website_list.png

   - Filter by **Name**, **User** or **Status**
   - The **Google Analytics Property** column shows whether a GA4 property is linked (see **Google Analytics Property** below)
   - Select one or more rows to **Activate**, **Inactivate** or **Delete** them in bulk, or use the **Action** dropdown on a single row to **Edit** it
   - Click **New Website** to add one


~~~~~~~~~~~~~~
Create Website
~~~~~~~~~~~~~~

1) Go to **Admin Panel => Website Manager => New Website**

2) Enter details as following screen shot (this example shows an existing website being edited - a brand new one looks the same minus the **Client Report Link** row, which only appears once a website has been saved)

   .. image:: ../_static/sp_website_add.png

   - **User** - The owner of the website  *Eg:* spadmin

   - **Name** - The name of the website  *Eg:* Seo Panel

   - **Url** - The url to website page   *Eg:* https://www.seopanel.org/

      **Click on `Crawl Meta Data`** link to get the following details of website. You can also edit this details later.

   - **Title** - The title of the website

   - **Description** - The description of the website

   - **Keywords** - The keywords related to the website

   - **Google Analytics Property** - New in Seo Panel 7.0.0. Link one of your connected Google account's GA4 properties to this website - powers the **Analytics** dashboard tab and :doc:`website-analytics`. Click **Sync Google Analytics Properties** to refresh the list after connecting a Google account or creating a new property (see :doc:`google_connection`)

   - **Client Report Link** - New in Seo Panel 7.0.0, only shown once the website is saved. A no-login link you can hand to a client - it shows this website's report only, branded with your own logo/name instead of Seo Panel's. **Generate link** creates it, **Copy** copies it, and **Revoke** invalidates it immediately


You can also **edit, activate, deactivate and delete** websites using options available in the **Website Manager** page.


~~~~~~~~~~~~~~~
Import Websites
~~~~~~~~~~~~~~~

You can also **import group of websites** to seo panel using this feature.

1) Go to **Admin Panel => Website Manager => Import Websites**

2) Enter details as following screen shot

   .. image:: ../_static/sp_website_import1.png

   - **User** - The owner of the website  *Eg:* spadmin

   - **Website CSV File:** - The group of websites added in csv format

      **CSV format:**

      *name, url, meta title, meta description, meta keywords, status, analytics view id*

      The last column, **analytics view id**, is new in Seo Panel 7.0.0 and optional - leave it blank unless you already know the GA4 property ID to link (see **Google Analytics Property** above)


      **Click on `Sample CSV File`** link to get sample csv file and create your website csv file using it.


   - **Delimiter** - The delimiter character used in the csv format(default value is coma **`,`**)

   - **Enclosure** - The enclosure character used in the csv format when value contains delimiter(default value is double quotes **`"`**). *Eg:* `mango,orange`

   - **Escape** - The escape character used in the csv format(Default value is forward backslash **`\\`**)


3) Click **Proceed** - an **Import Summary** (Total / Valid / Invalid) appears once it finishes
