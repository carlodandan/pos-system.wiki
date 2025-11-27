A step-by-step guide to enable Google Sheets API, create branding, configure the OAuth 2.0 consent screen, generate credentials, and securely store what to save.

## Create a Google Cloud Project
* Visit the [Google Cloud Console](https://console.cloud.google.com/) and sign in.
* Select or create a new Project. Use a clear name like myapp-sheets-integration.
* Note the Project ID — you'll use it for organization and billing settings.

## Enable Google Sheets API
* In Cloud Console, with the correct project selected, go to APIs & Services > Library.
* Search for Google Sheets API and click Enable.

## Create OAuth 2.0 Consent Screen
The OAuth consent screen controls what end-users see when your app requests permission.

* In Cloud Console choose APIs & Services > OAuth consent screen.
* Choose User Type:
  * External — for apps used by general Google accounts (public).
  * Internal — only available to Google Workspace users in your organization.
* Fill in required fields:
  * App name — how users see your app.
  * User support email — contact email shown to users.
  * App logo — 1:1 square PNG recommended (at least 128×128). Keep file size small (<1 MB). This is required for publishing (production) and verification when using restricted scopes. Leave it blank for testing purposes.
  * App domain and Authorized domains — add your real domain (e.g., example.com) if you have one. This is required for publishing (production) and verification when using restricted scopes. Leave it blank for testing purposes.
  * Developer contact information — one or more emails to receive important notices.
  * Scopes: For read/write Sheets operations, add: `https://www.googleapis.com/auth/spreadsheets`
* If you want other user to test it, add their google e-mail address as testers.
  * Visit [Audience](https://console.cloud.google.com/auth/audience) > Test Users > + Add Users
* Create OAuth2.0 Client IDs.
  * Visit [Client](https://console.cloud.google.com/auth/clients) > + Create Client
  * Application Type: `Web Application`
  * Name: `Any of your choice`
  * Authorised JavaScript origins > + Add URI > Add all possible localhost URI to avoid CORS-related issue avoid origin.
  * Authorised redirect URIs > + Add URI > Add all possible localhost URI to avoid CORS-related issue avoid origin.
  * Save `client_id` and `client_secret` for later.



