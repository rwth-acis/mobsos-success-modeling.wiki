# OpenID Connect Setup

Here is how you enable OIDC on your MobSOS Success Modeling Web frontend.
For this guide we assume, that you are already able to visit your deployed Web frontend.

## 1. Register a new client
Log in at [https://api.learning-layers.eu/o/oauth2/](https://api.learning-layers.eu/o/oauth2/) and register a new OIDC client under the *Self-service client registration* page.
1. In the *Main* settings
 * Choose a reasonable *client name*
 * Add the URL of your deployed frontend to the *Redirect URI(s)*
 * Set *Application Type* to *Web*
2. In the *Access* setting
 * Set *Grant Types* to *implicit*
 * For *Response Types* choose **only** *token* and *token id_token*
You can leave the other values at default. Now press *save*, and store the generated *Client ID*, *Client Secret*, *Client Configuration URL* and *Registration Access Token* somewhere securely. You may need them for later editing.

## 2. Configure the frontend
Change the property `data-clientid` in your `index.html` to your newly generated Client ID.