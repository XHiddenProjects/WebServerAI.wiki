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

## Configuration

<markdown-accessiblity-table data-catalyst=""><table tabindex="0">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th>Default</th>
<th>Allowed values</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>enabled</td>
<td><em>Boolean</em></td>
<td><code>True</code></td>
<td><code>True</code> / <code>False</code></td>
<td>Enables the software</td>
</tr>
<tr>
<td>theme</td>
<td><em>String</em></td>
<td><code>"light"</code></td>
<td><code>"light"</code> / <code>"dark"</code></td>
<td>Sets the theme for the UI.</td>
</tr>
<tr>
<td>codeTheme</td>
<td><em>String</em></td>
<td><code>"default"</code></td>
<td><strong>PrismJS available themes</strong></td>
<td>Sets the code blocks to the correct PrismJS themes</td>
</tr>
<tr>
<td>status</td>
<td><em>String</em></td>
<td><code>"opened"</code></td>
<td><code>"Opened"</code> / <code>"Closed"</code></td>
<td>Sets the UI collapse status</td>
</tr>
<tr>
<td>position</td>
<td><em>String</em></td>
<td><code>"bottom right"</code></td>
<td><code>"top left"</code> /<code> "top center"</code> / <code>"top right"</code> / <code>"center left"</code> / <code>"center right"</code> / <code>"bottom left"</code> / <code>"bottom center"</code> / <code>"bottom right"</code></td>
<td>Sets the position of the UI</td>
</tr>
<tr>
<td>history.save</td>
<td><em>String</em></td>
<td><code>"session"</code></td>
<td><code>"session"</code> / <code>"local"</code></td>
<td>Saves the users history</td>
</tr>
<tr>
<td>ui.preview</td>
<td><em>String</em></td>
<td><code>null</code></td>
<td><code>&lt;Element:IFrame&gt;</code></td>
<td>Previews your updated page while removing all non-important elements</td>
</tr>
<tr>
<td>ui.previewBtn</td>
<td><em>String</em></td>
<td><code>null</code></td>
<td><code>&lt;Element:Button&gt;</code></td>
<td>A button to update the IFrame with the page update</td>
</tr>
<tr>
<td>ui.chatbox</td>
<td><em>Stirng</em></td>
<td><code>null</code></td>
<td><code>&lt;Element:Textarea&gt;</code> / <code>&lt;Element:Input[type="text"]&gt;</code></td>
<td>Uses a custom textbox, except for the UI</td>
</tr>
<tr>
<td>ui.submit</td>
<td><em>String</em></td>
<td><code>null</code></td>
<td><code>&lt;Element:Button&gt;</code></td>
<td>Uses a custom button for submission of users input</td>
</tr>
<tr>
<td>ui.history</td>
<td><em>String</em></td>
<td><code>null</code></td>
<td><code>&lt;Element:Div&gt;</code></td>
<td>Uses a custom container as a history viewer</td>
</tr>
<tr>
<td>ui.language</td>
<td><em>String</em></td>
<td><code>Browsers language</code></td>
<td><a href="https://github.com/XHiddenProjects/WebServerAI/wiki/Languages#available-languages"><code>Available language support</code></a></td>
<td>Sets the UI to a specified language</td>
</tr>
<tr>
<td>cte</td>
<td><em>Boolean</em></td>
<td><code>True</code></td>
<td><code>True</code> / <code>False</code></td>
<td>Allows Cursor-Targeting Element</td>
</tr>
<tr>
<td>extensions</td>
<td><em>Object</em></td>
<td><code>{}</code></td>
<td><code><a href="#extensions"><strong>Allowed extensions</strong></a></code></td>
<td>Add <em>build</em> extensions here</td>
</tr>
</tbody>
</table></markdown-accessiblity-table>

## Configuring Python

**NOTE: you can skip this if you are using XAMPP local server**

1. To Configure Python you must be able to find the `.../python.exe` compiler and copy the file path
2. Go to the _settings.json_ in the *data* folder and change the [`pythonConfig->execPath`](https://github.com/XHiddenProjects/WebServerAI/wiki/Settings#python-setting) and replace _"C:\xampp\htdocs\WebServerAI\\.venv\Scripts\python.exe"_ with the correct format of your execution path.
3. Now go to every Python file and replace _"C:\xampp\htdocs\WebServerAI\\.venv\Scripts\python.exe"_ on `line 1` with the compiler path.