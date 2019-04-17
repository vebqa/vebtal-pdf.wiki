# Commands

| command         | target                            |value                          | description                  | 
| ----------------|-----------------------------------|-------------------------------|------------------------------|
| Open            | path/to/documentToTest.pdf        |                               | open a pdf document file     |
| close | | |
| capturePageScreenshot | page=x | path/to/image.png | save a page as *.png file to disk|
| extractImages | page=x | path/to/folder | extract all images of the given page |
| showFormFields | | |
| storeFieldAction | name=partial field name | |
| type | name=partial field name | text |
| validate | path/to/file | | validate a document against PDF/A-1b|
| verfiyNumberOfPages | int:expected | | |
| verifyAuthor | text | | |
| verifyCreationDate | yyyy-MM-dd-hh-mm-ss | | checks creation date |
| verifyFieldEmpty | name=partial field name | |
| verifyFieldText | name=partial field name | text |
| verifySubjext | text | | |
| verifyTitle | text | | |
| verifyText | page=x | | |
| verifyText | page=x;x=left;y=top;height=n;width=m | | |

