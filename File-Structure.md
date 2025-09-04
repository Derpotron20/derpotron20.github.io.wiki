## File Structure Diagram  
<img width="116" height="346" alt="Screenshot 2025-09-04 125036" src="https://github.com/user-attachments/assets/534fa3f6-e936-4382-92ad-36e5a5081210" />

## Explanation
* `Economics Statistics Website`: Contains all programs, individual pages belong in root folder.  
  * `assets`: Contains All non-program files that need to be stored/loaded.  
  * `src`: Contains All programs that need to be loaded on command.  
    * `components`: Contains html files that need to by dynamically loaded.  
      * `def`: Definition html files that get dynamically loaded.  
      * `stat`: Same as def, but for statistics.  
    * `dynamic-loading`: JavaScript files for the loading of html files in components folder.  


## Structure for Dynamic HTML files.
The dynamic HTML files below are structured as shown below, and loaded in by the corresponding JavaScript file.  

stat:  
```html
<h3>Group:</h3>
<ul>
    <li>State Name:</li>
    <p class="list">Stat Value + Measurement</p>
</ul>
```
def:  
```html
<h3>Module:</h3>
<ul>
    <li>Term:</li>
    <p class="list">Definition.</p>
</ul>
```