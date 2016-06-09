**Since version 1.0 this is obsolete. Users can define custom domains from the extensions settings "Permissions" tab without any coding.**



This is a by example type of tutorial about how to add your custom domain to Toggl Button extension.

As an example let's say I have my Teamweek service on a domain called planning.mycompany.com instead of teamweek.com.

Adding this domain to Toggl Button extension can be done as follows.

### Clone the Toggl Button repo  
    
    git clone git@github.com:toggl/toggl-button.git

### Add your domain and connected service information to manifest.json file

Add url permission:

    "permissions": [
      "tabs",
      "*://*.toggl.com/*",
      "*://*.teamweek.com/*",
      "*://planning.mycompany.com/*",
      ...

Add common content script matching:

    "content_scripts": [
    {
      "matches": [
        "*://*.teamweek.com/*",
        "*://planning.mycompany.com/*",
        ...
        "*://*.wunderlist.com/*"
      ]
    },

Add service specific content script matching:

    {
      "matches": ["*://planning.mycompany.com/*"],
      "js": ["scripts/content/teamweek.js"]
    },

### Save file and load the extension

1.  Navigate to `chrome://extensions/` and enable "Developer Mode".
2.  Choose "Load unpacked extension..."
3.  Open the src directory in the toggl-button directory you cloned and follow the prompts to install.