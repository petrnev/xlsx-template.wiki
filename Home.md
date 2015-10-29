# Job posting

We need simple web site and Windows Form application in C# or node.js. C# is preffered.

You select company from list, upload excel document and then download excel template, where they will be filled by specific columns from the uploaded file.

Website and Windows applications will look exactly the same.

Applications will do:

1. Select the companies
List of companies will be on disk in a file companies.json. They are loaded and will be selected. Items can be changed, deleted and saved. 'name' is unique when it is changed, creates a new item.

2. import file
will only be allowed to import * .xslx
the file will pass through all tabs and process only those who are on some field (settings.json / tabPatternLocation) contain text (settings.json / tabPatternText)
in these tabs are loaded columns listed in (settings.json / exportColumns)

3. In the error region must be number of processed tabs and records (and errors)

4. export file
if you click on export button, you download template file with filled columns from import file.

4. In the error region the number of processed taboos and records (if any bugs)

5.  import and export button theoretically can merge into one button

I hope from attachments it will be clearly.

You are welcome to ask me more questions. Good luck everyone. 
