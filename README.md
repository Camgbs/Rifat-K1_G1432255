# Discover Cardiff

A visitor guide to six places in Cardiff. Search by name or area, choose a category and save places for later.

## Run on Windows with Chrome

1. Extract the whole ZIP to a new folder. Do not open files inside the ZIP.
2. Stop any running Live Server using its status bar port button or the command Live Server: Stop Live Server. Close the old website tabs and old VS Code project window.
3. In VS Code, choose File > Open Folder and select the extracted Cardiff City Guide folder containing index.html. Alternatively, open Cardiff City Guide.code-workspace from that same folder. Trust the folder only if you recognise its contents.
4. Install or enable Live Server by Ritwick Dey from Extensions.
5. Right-click index.html in the VS Code Explorer and choose Open with Live Server.
6. The configured address is http://127.0.0.1:5501/index.html. If Live Server reports a different port, use the actual address it opens. Do not use a file:/// address, a previous port or an old browser bookmark.
7. Edit the file in this workspace and press Ctrl+S. Live Server should refresh Chrome. If necessary, press Ctrl+Shift+R in Chrome once. If the wrong page still opens, stop Live Server and reopen the extracted project folder, then start it again.

The workspace uses a relative folder path (.) and the project settings select Chrome and enable Auto Save after one second. The new port separates this project from an older server on port 5500. Browser storage is specific to the address and port, so previously saved favourites and the detail counter may not appear on the new address. New favourites will persist on the new address.

The website uses HTML, CSS and vanilla JavaScript. It has no build step. Chrome must be installed on the computer. Windows file associations and icons are separate from the browser Live Server opens.

## Files

- The five HTML files contain the pages and their navigation.
- css/style.css controls the layout, including the two-column tablet and three-column desktop views.
- js/places.js holds the six attractions, photo descriptions and visitor links.
- js/script.js handles search, categories, details, favourites and form checks.
- images/ contains the local photographs. The About page lists the photographers, original images, licences and visitor references.
- evidence/ contains the test record and accessibility audit notes.
- WORKBOOK.md includes a walkthrough and a plan for the recorded demonstration.

The About page counts how often attraction details have been opened in this browser. The contact form checks the fields locally. It does not send messages.

## Current version and testing

The original green, cream, gold and red colour scheme has been restored. The brand label uses lowercase text. The original pages, stylesheet, JavaScript, photographs and evidence have been preserved. The workspace and Live Server settings were corrected. Existing audit screenshots and test records are historical evidence; confirm the final website on your own computer and record any new Lighthouse results separately.

## Coursework

Keep a record of assistance used in preparing the site and follow your course disclosure rules. Use your own evidence to explain the design, code and testing in the 8-10 minute recording. Upload the final files to the course GitHub repository.
