.. title:: Mail Settings | SMTP, SendGrid & Test Email Delivery

.. meta::
   :description: Configure SMTP or SendGrid for outgoing mail (reports, alerts, password resets) and send a test email to confirm delivery works.


Mail Settings
~~~~~~~~~~~~~

Configures how Seo Panel sends outgoing mail (report emails, alerts, password resets, new user notifications). Mail works out of the box using PHP's own ``mail()`` function - only set this up if you need to send through a specific SMTP server or SendGrid instead.

1) Go to **Admin Panel => System Settings => Mail Settings**

   .. image:: ../_static/sp_settings_mail.png

   - **Enable SMTP** - Send mail through the SMTP server below instead of PHP's built-in ``mail()``
   - **SMTP Host** / **SMTP Username** / **SMTP Password** / **SMTP Mail Port** - Your mail server's connection details
   - **Mail Encryption** - ``None``, ``SSL`` or ``TLS``, as required by your SMTP host
   - **Enable Sendgrid API** - Send through `SendGrid <https://sendgrid.com/>`_ instead of raw SMTP. Set **SMTP Host** to ``smtp.sendgrid.net`` and **SMTP Password** to your SendGrid API key - this toggle alone doesn't send mail via SendGrid without those two also set


~~~~~~~~~~~~~~~~~~~
Test Email Settings
~~~~~~~~~~~~~~~~~~~

Sends a one-off test email using whatever's configured above (or the PHP ``mail()`` default), so you can confirm mail delivery actually works before relying on it for reports and alerts.

1) Go to **Admin Panel => System Settings => Test Email Settings**

   .. image:: ../_static/sp_settings_test_email.png

   - **Email** - Where to send the test message
   - **Debug** - Shows the raw SMTP conversation/error output instead of just success-or-failure - turn this on if the test email doesn't arrive and you need to see why
