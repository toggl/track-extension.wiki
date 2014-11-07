This is a by example type of tutorial about how to add integration of a new tool to Toggl Button extension.

As an example I'm going to go through the process of adding an integration named SuperCoolTool (with url https://www.supercooltool.com) to Toggl Button extension.

Adding new integration tool to Toggl Button extension can be done as follows.

### Clone the Toggl Button repo  
    
    git clone git@github.com:toggl/toggl-button.git

### Add your new tool to manifest.json file permissions

Add url permission:

    "permissions": [
      "tabs",
      "*://*.toggl.com/*",
      "*://*.teamweek.com/*",
      "*://*.supercooltool.com/*",
      ...

Add common content script matching:

    "content_scripts": [
    {
      "matches": [
        "*://*.teamweek.com/*",
        ...
       "*://*.supercooltool.com/*"
      ]
    },

Add service specific content script matching:

    {
      "matches": ["*://*.supercooltool.com/*",],
      "js": ["scripts/content/supercooltool.js"]
    },

### Create contents script for adding button to the service's page

Create the file that you referenced in the manifest file. In our case it is named `supercooltool.js`
We create it into the path:

 `src/scripts/content/supercooltool.js`

This is the script that determines where an how the toggl button is displayed on the page.

The script should look something like this:

  /*jslint indent: 2 */
  /*global $: false, document: false, togglbutton: false*/
  'use strict';

  togglbutton.render('#task:not(.toggl)', {observe: true}, function (elem) {
    var link,
      description = $('.title', elem).textContent,
      project = $('.project', elem).textContent;

    link = togglbutton.createTimerLink({
      className: 'supercooltool',
      description: description,
      projectName: project
    });

    $('.link-list').appendChild(link);
  });

Let's go through it step by step:

Header
  /*jslint indent: 2 */
  /*global $: false, document: false, togglbutton: false*/
  'use strict';

  togglbutton.render('#task:not(.toggl)', {observe: true}, function (elem) {
    var link,
      description = $('.title', elem).textContent,
      project = $('.project', elem).textContent;

##### Link
className - this should be same as the tools name
description - this is the description value that was set in the previous point
project - this is the project value that was set in the previous point

    link = togglbutton.createTimerLink({
      className: 'supercooltool',
      description: description,
      projectName: project
    });
##### Toggl button location
The '.link-list' class is a to the end of which the toggl button will be inserted.
    $('.link-list').appendChild(link);
  });

(optional)
After completing the script it is advised you run make lint int the root directory of the program. This shows all the linting errors that appear in the script. 

### Update README.md with your tool information

There's three places you have to add your tool here. Right at the bottom there is list of url-s.
Add you tool url after the last tool. 
If the last tool is:

`  [27]: https://www.toodledo.com/`

add your tool to the next line

`  [28]: https://www.supercooltool.com/`

Now there are two more places where all the tools are listed add your tool name there like this:

` - [SuperCoolTool][27]`

If you have done all that you are ready to submit a pull request. Toggl Button developers will review what you have done and if all is good it will be merged shortly. 

### Some user created service integration examples

* [Toodledo](https://github.com/toggl/toggl-button/pull/148)
* [Zendesk](https://github.com/toggl/toggl-button/pull/79)
* [YouTrack](https://github.com/toggl/toggl-button/pull/60)
