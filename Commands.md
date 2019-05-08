# Commands

| command         | target                            |value                          | description                  | 
| ----------------|-----------------------------------|-------------------------------|------------------------------|
| Open            | path/to/documentToTest.pdf        |                               | open a pdf document file     |
| close | | | close the document |
| capturePageScreenshot | page=x | path/to/image.png | save a page as *.png file to disk|
| extractImages | page=x | path/to/folder | extract all images of the given page |
| showFormFields | | | show available form field with their partial name, complete path, object information and available script information (C/F/K/V) |
| storeFieldAction | name=partial field name | | store the underlaying action script in the given buffer |
| type | name=partial field name | text | type the text into the given field |
| validate | path/to/file | | validate a document against PDF/A-1b|
| verfiyNumberOfPages | int | | |
| verifyAuthor | text | | |
| verifyCreationDate | yyyy-MM-dd-hh-mm-ss | | checks creation date |
| verifyFieldActionChecksum | name=partial field name | checksum ssh256 | verify that an underlaying script has the given checksum |
| verifyFieldEmpty | name=partial field name | | | verify that a field is empty |
| verifyFieldText | name=partial field name | text | verify that a field matches the expected text |
| verifyFieldScript | name=partial field name;action=c^f^k^v | | verify that a field has the specified script (*)|
| verifySubjext | text | | |
| verifyTitle | text | | |
| verifyText | | text | verify that a document contains a given text |
| verifyText | page=x | text | verify that a specific page of a document contains a given text |
| verifyTextByArea | page=x;x=left;y=top;height=n;width=m | text | |

(*) use the following values: calculate, format, keystroke, validate

