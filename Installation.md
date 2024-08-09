## Install using NPM
To use the NPM installation type:
`npm install(i) webserverai`

## Install by ZIP
1. Download and take out the WebServerAI folder from the WebServerAI_Master folder.
2. Place the folder in the ROOT directory to allow all folders to be accessed.
3. Go to a project to work with and enter the following instructions to enable it.

## Enabling the AI
To enable the AI you must go to the file that you will be using and type:
_Note: "wsa-exclude" is required for preview reasons and space-saving!_

```html
<script src=".../main.js" type="module" wsa-exclude></script>
```
**OR**

```html
<script type="module" wsa-exclude>
import WebServerAI from '../assets/AI/js/webserverai.min.js'; // Get WebServerAI from assets
import Events from '../assets/AI/js/components/Events.js'; // Get Events from the components [Optional]

if(window.WebServerAI!==undefined){ // Check if WebServerAI is active
        let wsaEvent = new Events(); // Load the events library
        let wsc = new WebServerAI({ //Create a new WebServerAI object
            enabled: true, // Enable the software
            theme: 'dark', // Change the theme light/dark [Optional]
            codeTheme: 'default', // Change the theme for prismJS [Optional]
            status: 'opened', // Set the UI collapse status [Optional]
            position: 'bottom right', // Sets the position of the UI [Optional]
            history:{
                save: 'session' // Saves history as a sessionStorage [Optional]
            },
            cte: true, // Enables Click-targeting element
            extensions:{} // Load build extensions here
        });
        wsc.load(); // Load the UI
        wsc.submit(($input)=>{
            if($input){
                wsc.addCmd($input);
                wsc.send($input, true);
            }
        }); // Trigger events on submit
        wsc.clearTextbox(); // Clears the textbox after submitting
}
</script>
```
