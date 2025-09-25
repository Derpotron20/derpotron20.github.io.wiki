## File Structure Diagram  
<img width="114" height="385" alt="Screenshot 2025-09-23 091623" src="https://github.com/user-attachments/assets/d208b5fe-c43e-4e06-85c0-59eeb7b05c4d" />
<img width="162" height="330" alt="Screenshot 2025-09-23 091740" src="https://github.com/user-attachments/assets/1b769524-577d-4629-b81b-5570680651ad" />
<img width="159" height="135" alt="Screenshot 2025-09-23 091827" src="https://github.com/user-attachments/assets/b89c55b6-825d-434e-990b-c3cc58a8f318" />



## Explanation
* `Economics Statistics Website`: Contains all programs, individual pages belong in root folder.  
  * `assets`: Contains All non-program files that need to be stored/loaded.  
    * `graphs`: Contains non-cosmetic graphs used for viewing long-term trends and older values.
  * `src`: Contains All programs that need to be loaded on command.  
    * `components`: Contains html files that need to by dynamically loaded.  
      * `def`: Definition html files that get dynamically loaded.  
      * `stat`: Same as def, but for statistics.  
    * `dynamic-loading`: JavaScript files for the loading of html files in components folder.  


## Structure for Dynamic HTML files.
The standard dynamic HTML files below are structured as shown below, and loaded in by the corresponding JavaScript file.  

`stats`:  

```html
<h3>Group:</h3>
<ul>
    <li>Statistic Name:</li>
    <p class="list">Stat Value + Measurement</p>
</ul>
```
`def`:  
```html
<h3>Module:</h3>
<ul>
    <li>Term:</li>
    <p class="list">Definition.</p>
</ul>
```
  
There are other possible combinations for `<li></li>` including:  
`image`:
```html
<li>Main Text:</li>
<p class="list">Secondary Text</p>
<a href="link/to/image.page" target="_blank"><img src="Image/storage.jpeg" alt="Alternate text"></a>
```

Secondary List  
`base`:
```html
<div id="winners-losers"></div>
```
`linked`:
```html
<li>Secondary List Name:</li>
<ul class="secondary">
    <li>Element 1</li>
    <li>Element 2</li>
    <li>etc.</li>
</ul>
```