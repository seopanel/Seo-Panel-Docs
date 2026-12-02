.. title:: Membership Subscription Plugin for SEO Panel | PayPal & Stripe Payment Integration

.. meta::
   :description: Membership Subscription plugin for SEO Panel manages user subscriptions, orders, invoices and payments via PayPal and Stripe with automated email notifications and cron-based renewal reminders.
   :keywords: membership subscription plugin, seo panel subscription, seo panel paypal stripe, user subscription management, invoice generator seo panel


Membership Subscription
~~~~~~~~~~~~~~~~~~~~~~~~

.. raw:: html

   <div style="background: linear-gradient(135deg, #4c1d95 0%, #6d28d9 50%, #7c3aed 100%); border-radius: 10px; padding: 18px 24px; margin: 16px 0 28px 0; display: flex; align-items: center; justify-content: space-between; flex-wrap: wrap; gap: 14px; box-shadow: 0 4px 14px rgba(76,29,149,0.35);">
     <div style="display: flex; align-items: center; gap: 16px;">
       <div style="background: rgba(255,255,255,0.15); border-radius: 8px; width: 48px; height: 48px; display: flex; align-items: center; justify-content: center; flex-shrink: 0;">
         <i class="fas fa-credit-card" style="color: #fff; font-size: 22px;"></i>
       </div>
       <div>
         <div style="display: flex; align-items: center; gap: 8px; margin-bottom: 4px;">
           <span style="color: #fff; font-size: 16px; font-weight: 700; line-height: 1;">Membership Subscription Plugin</span>
           <span style="background: rgba(255,255,255,0.2); color: #fff; font-size: 11px; font-weight: 600; padding: 2px 8px; border-radius: 20px; line-height: 1.5;">v3.0.0</span>
         </div>
         <div style="color: rgba(255,255,255,0.82); font-size: 13px; line-height: 1.4;">Full subscription &amp; payment management with <strong style="color:#fff;">PayPal &amp; Stripe</strong> — orders, invoices &amp; automated renewals.</div>
       </div>
     </div>
     <a href="https://www.seopanel.org/plugin/l/65/membership-subscription/" target="_blank"
        style="display: inline-flex; align-items: center; gap: 8px; background: #fff; color: #4c1d95; padding: 10px 22px; border-radius: 7px; font-weight: 700; font-size: 14px; text-decoration: none; box-shadow: 0 2px 8px rgba(0,0,0,0.18); white-space: nowrap; transition: opacity .2s;"
        onmouseover="this.style.opacity='.88'" onmouseout="this.style.opacity='1'">
       <i class="fas fa-download"></i> Download
     </a>
   </div>

Membership Subscription is a comprehensive payment and subscription management plugin for SEO Panel. It enables you to sell access to SEO Panel user types (plans) via PayPal and Stripe, manage orders and payments, generate branded invoices, send automated email notifications, and run renewal reminders via cron — all from within SEO Panel.

.. image:: ../_static/sp_sub_orders.png
   :alt: Membership Subscription Order Manager showing orders list with payment status, user and plan details

The plugin menu provides the following sections:

- **Orders** – View and manage all subscription orders and payments
- **User Type Manager** – Define subscription plans and user type settings
- **Payment Gateway Manager** – Configure PayPal and Stripe (admin only)
- **Email Template Manager** – Customise transactional email templates (admin only)
- **Cron Command** – Automate renewal reminders (admin only)
- **Settings** – Global plugin configuration (admin only)

~~~~~~~~~~~~~~~~~~
Orders
~~~~~~~~~~~~~~~~~~

The Orders section lists all subscription purchases (internally these are called "invoices" in the database, but the UI and menu both call them Orders). Each row shows the order type (**register**, **upgrade** or **renew**), user, plan name, quantity, amount, total, last-updated time and status.

**Filters:** Search by name and filter by user.

Status is one of **Success**, **Pending**, **Cancelled** or **Error** - only the first three have a distinct colour badge in the list; Error renders with the same badge style as Pending.

**Viewing an Order**

Click **View** on any order to open its full detail page, which includes:

- Order ID, date, status, transaction ID and user
- **Paid By** - which payment gateway was used
- **Type** - register / upgrade / renew
- An **Order Items** table (item, quantity, amount, total)
- A **Transaction Log** with raw gateway responses/notes

.. image:: ../_static/sp_sub_invoice.png
   :alt: Membership Subscription invoice showing order details, user information and payment summary

**Order Actions**

Each row in the list only has two actions - there's no way to manually mark an order as paid or delete one from this screen:

- **View** – Open the full order detail page shown above
- **PDF** – Download the invoice as a PDF directly

~~~~~~~~~~~~~~~~~~
User Type Manager
~~~~~~~~~~~~~~~~~~

User Type Manager (accessible via the sidebar link to SEO Panel's core User Types page) is where subscription plans are defined. Each user type becomes a purchasable plan. With this plugin active, the New/Edit User Type form gains two extra fields alongside the usual access limits: a flat **Price (Monthly)** and a **Free Trial Period (Days)** - there's no separate billing-period selector, every plan is billed monthly.

~~~~~~~~~~~~~~~~~~~~~~~~
Payment Gateway Manager
~~~~~~~~~~~~~~~~~~~~~~~~

.. image:: ../_static/sp_sub_payment_gateways.png
   :alt: Membership Subscription Payment Gateway Manager showing PayPal and Stripe configuration cards

Payment Gateway Manager (admin only) configures the payment providers used for checkout. It ships with three gateway entries out of the box, each an independently-activatable card:

- **Paypal Standard** – the live PayPal gateway. Configure with your **Paypal Business Email** and **Paypal Token** (this is classic PayPal Standard/IPN, not a Client ID/Secret OAuth integration).
- **Paypal Standard Sandbox** – a separate gateway entry for PayPal's sandbox, with the same Business Email/Token fields, so you can test checkout without touching the live configuration.
- **Stripe** – configure with your **Stripe Publishable Key** and **Stripe Secret Key**.

Each card shows its current status (Active / Inactive). Only one gateway needs to be Active for checkout to work; use **Edit Settings** to update credentials and **Activate**/**Inactivate** to toggle a gateway without deleting its configuration.

~~~~~~~~~~~~~~~~~~~~~~
Email Template Manager
~~~~~~~~~~~~~~~~~~~~~~

.. image:: ../_static/sp_sub_email_tpl.png
   :alt: Membership Subscription Email Template Manager showing the two renewal and expiry email templates

Email Template Manager (admin only) lets you customise the transactional emails sent to users at key subscription lifecycle events. There are two templates:

- **SUBSCRIPTION_RENEWAL_REMINDER** – sent ahead of a subscription's renewal date
- **SUBSCRIPTION_EXPIRED_NOTIFICATION** – sent once a subscription has expired

There's no separate order-confirmation or payment-failed template - these two cover the plugin's automated (cron-driven) notifications only.

Each template has a **Subject** and rich-text **Email Body** (powered by TinyMCE). Use dynamic placeholders in the body to insert user-specific data such as name, plan and expiry date.

To edit a template:

1. Click **Edit Template** on the card
2. Update the **Subject** and **Email Body**
3. Click **Proceed** to save

~~~~~~~~~~~~
Cron Command
~~~~~~~~~~~~

.. image:: ../_static/sp_sub_cron.png
   :alt: Membership Subscription Cron Command showing the default daily renewal/expiry cron job

The Cron Command section (admin only) provides the server command to automate subscription renewal reminder emails and expiry processing. By default it runs once a day at midnight:

.. code-block:: bash

   0 0 * * * php /path/to/seopanel/plugins/Subscription/cron.php

Access via **Admin Panel → Membership Subscription → Cron Command** to get the pre-filled command for your installation path.

~~~~~~~~
Settings
~~~~~~~~

.. image:: ../_static/sp_sub_settings.png
   :alt: Membership Subscription Settings showing the default payment plugin and renewal/expiry reminder day thresholds

Plugin Settings (admin only) is short - there's no currency or company-details configuration here, just:

- **Default Payment Plugin** – which configured gateway checkout uses when a user doesn't choose one
- **Membership Renewal Reminder 1 (Before)** – days before expiry to send the first renewal reminder (default: 14)
- **Membership Renewal Reminder 2 (Before)** – days before expiry to send the second renewal reminder (default: 7)
- **Membership Expired Notification (After)** – days after expiry to send the expired notification (default: 3)

Update the values and click **Proceed** to save.
