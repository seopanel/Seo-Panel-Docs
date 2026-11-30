.. title:: Local AI Settings | Connect Seo Panel to a Local Ollama Instance

.. meta::
   :description: Connect Seo Panel to your own local Ollama instance to power AI summary buttons on report pages - self-hosted, nothing sent to a third party.


Local AI Settings
~~~~~~~~~~~~~~~~~~

New in Seo Panel 7.0.0. Connects Seo Panel to a local `Ollama <https://ollama.com/>`_ instance running on your own server or network, powering the optional **Summarize with AI** trend buttons found on several report pages (including AI Insights). Nothing here is sent to a third party - the request goes from your Seo Panel server straight to your own Ollama instance.

1) Go to **Admin Panel => System Settings => Local AI Settings**

2) Enter details as following screen shot

   .. image:: ../_static/sp_settings_local_ai.png

   - **Enable Local AI** - Master switch for this feature

   - **Ollama Base URL** - Where your Ollama instance listens, *Eg:* ``http://localhost:11434``

   - **Ollama Model** - The model name to use, *Eg:* ``llama3.2:3b`` - must already be pulled on that Ollama instance

   **Click on `Verify connection`** link to confirm Seo Panel can reach your Ollama instance before relying on it
