.. title:: Google Settings | API Key, OAuth2, reCAPTCHA & Analytics Tracking

.. meta::
   :description: Set up a Google API key and OAuth2 credentials for Webmaster Tools, PageSpeed Insights and Analytics, enable reCAPTCHA on login forms, and add your own Analytics tracking code - all from Seo Panel's Google Settings page.


Google Settings
~~~~~~~~~~~~~~~

Setup **Google API Key** and **OAuth2 credentials**  to get website informations from google api resources.


~~~~~~~~~~~~~~
Google API Key
~~~~~~~~~~~~~~

**Google API** key is mainly used for accessing public api resources like **Pagespeed checker**


1) Go to **Admin Panel => System Settings=> Google Settings**

2) **Click on `Click here to get Google API Key`** link to get google API key

   https://support.google.com/googleapi/answer/6158862?hl=en

3) Enter google api key generated from above step.

   .. image:: ../_static/sp_google_settings.png

   - **Google API Key** - The google API key generated using above step


**Click on `Verify connection`** link to verify the API Key settings are working


~~~~~~~~~~~~~~~~~~~~~~~~~
Google OAuth2 credentials
~~~~~~~~~~~~~~~~~~~~~~~~~

Google OAuth2 credentials used for accessing private api resources using secured connection.
It requires user authentication to access the api resources.

**Eg:** Webmaster Tools

1) Go to **Admin Panel => System Settings=> Google Settings**

2) **Click on `Click here to get Google API Client Id`** link to get OAuth2 credentials

   https://developers.google.com/adwords/api/docs/guides/authentication

   **Steps to create the OAuth2 credentials**

   1) Go to the **API Console**

      https://console.developers.google.com/

   2) From the projects list, select a project or create a new one.

   3) If the APIs & services page isn't already open, open the left side menu and select **APIs & services**.

   4) On the left, choose **Credentials**

   5) Click **Create credentials** and then select **OAuth client ID**

      .. image:: ../_static/google_qauth_step1.png

   6) Configure **Consent Screen**, If you didn't configure earlier. Click on **Configure consent screen**

      .. image:: ../_static/google_qauth_step2.png

   7) Configure **Consent Screen** like below image

      .. image:: ../_static/google_qauth_step3.png


      If your seo panel is setup in a link

      http://testdomain.com/seopanel or http://seopanel.testdomain.com/

      Add **testdomain.com** in **Authorised domains** section.


   8) Once Consent Screen is configured, Click on **Create credentials** and then select **OAuth client ID**

      .. image:: ../_static/google_qauth_step1.png

   9) You will be redirected to a page like below image and Select **Application type**  as **Web application**

	  .. image:: ../_static/google_qauth_step4.png


      - **Authorised JavaScript origins**

         If your seo panel is setup in a link http://testdomain.com/seopanel use http://testdomain.com

         If your seo panel is setup in a link http://seopanel.testdomain.com/ use http://seopanel.testdomain.com


      - **Authorised redirect URIs** - From below image screen copy **Authorised redirect URI**

         .. image:: ../_static/sp_google_settings.png


   10) After submission you will get Google **Client Id** and **Client Secret** from below screen

      .. image:: ../_static/google_qauth_step5.png


      Enter details as following screen shot

         .. image:: ../_static/sp_google_settings.png

         - **Google API Client Id** - The google **Client Id** generated using above step

         - **Google API Client Secret** - The google **Client Secret** generated using above step


3) **Enable Google API** used for seo panel


      1) **Webmaster Tools**

         Go to https://console.developers.google.com/apis/library/searchconsole.googleapis.com

         Then click on **ENABLE** button


      2) **PageSpeed Insights API**

         Go to https://console.developers.google.com/apis/library/pagespeedonline.googleapis.com

         Then click on **ENABLE** button


      3) **Google Analytics API**

         Go to https://console.developers.google.com/apis/library/analyticsreporting.googleapis.com

         Then click on **ENABLE** button


4) **Connect to your google account**


	Each user needs to **connect** to their own google account to provide access to their webmaster tools, analytics etc

	.. include:: google_connection.rst


~~~~~~~~~~~~~~~~~~
reCAPTCHA Settings
~~~~~~~~~~~~~~~~~~

Protects the public **Register** and **Forgot Password** forms from bots, using Google reCAPTCHA. Same **Google Settings** page as above.

1) Go to **Admin Panel => System Settings => Google Settings**

   - **Enable reCAPTCHA** - Master switch - turns the check on for both the Register and Forgot Password forms
   - **reCAPTCHA Site Key** / **reCAPTCHA Secret Key** - From your `Google reCAPTCHA admin console <https://www.google.com/recaptcha/admin>`_


~~~~~~~~~~~~~~~~
Google Analytics
~~~~~~~~~~~~~~~~

Google analytics code used to know the number of visitors accessing your seo panel.

1) Go to **Admin Panel => System Settings=> Google Settings**

2) Enter details as following screen shot

   .. image:: ../_static/sp_google_settings.png

   - **Google Analytics Tracking Code** - Enter the corresponding code from google analytics for your seo panel.

Go to google analytics dashboard and verify the code is working.
