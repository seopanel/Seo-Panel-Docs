.. title:: Two-Factor Authentication | Secure Your Seo Panel Login

.. meta::
   :description: Protect your Seo Panel login with a TOTP authenticator app (Google Authenticator, Authy, 1Password) on top of your password, plus one-time backup codes.


Two-Factor Authentication
~~~~~~~~~~~~~~~~~~~~~~~~~~

Protect your own login with a TOTP authenticator app (Google Authenticator, Authy, 1Password, etc.), on top of your password.

1) Go to **Admin Panel => My Account => My Profile => Two-Factor Authentication**

   .. image:: ../_static/sp_two_factor_setup.png

   - Add the **Secret key** to your authenticator app manually, or follow the **Setup link** - some apps/password managers can import directly from it
   - Enter the 6-digit code your app shows and click **Confirm and enable**
   - You're then shown a set of one-time-use **backup codes** - save them somewhere safe, they're shown only once and let you log in if you lose your authenticator device
   - Once enabled, you can **Regenerate backup codes** (invalidates the old set) or **Disable** two-factor authentication (requires your current password either way)
   - With two-factor enabled, logging in asks for the 6-digit code (or a backup code) as a second step after your password
