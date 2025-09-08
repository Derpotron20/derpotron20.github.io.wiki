## File Structure Diagram  
<img width="117" height="381" alt="Screenshot 2025-09-09 074643" src="https://github.com/user-attachments/assets/4318c202-803c-41ed-b490-a23b9a2c336b" />
<img width="123" height="296" alt="Screenshot 2025-09-09 074528" src="https://github.com/user-attachments/assets/1911442b-0b72-44d2-9e32-49097c8d54dc" />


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