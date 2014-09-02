Initialize document object
==========================

First, create a new `Doc` class to create a  "document object". 
```
import std.stdio;
import harud;

void main() {
   Doc pdf = new Doc();
   ...
```

# Manage exceptions
When somethings go wrong an `HarudException` was thown.

```
import std.stdio;
import harud;

void main() {
   Doc pdf = new Doc();
   Page page0 = pdf.addPage(); /// Add a new page to the document
   try {
      page0.width = 1; // <- ERROR: page width cannot be 1!
   } catch(HarudException e) {
      writeln("exp:", e.msg, " num:", e.errCode);  
   }
}
```
will print:
```
exp:Page invalid size num:4180
```

You can specify a user-defined error function ("errorCallback" here) in Doc constructor

```
import std.stdio;
import harud;

void main() {
  void errorCallback(uint error_number, uint detail_number) {
      writefln("err from callback %x, %s, (num %x)"
            , error_number
            , getErrorDescription(error_number), 
            detail_number);
   }
   Doc pdf = new Doc(&errorCallback);
   Page page1 = pdf.addPage(); 
   page1.width = 1;
}
```

will print 
```
err from callback 1054, Page invalid size, (num 0)
```

Set document object attributes
==============================
Set compression, encryption, page mode, and password if necessary.
```
// set compression mode
pdf.compressionMode = CompressionMode.all;
// set page mode to use outlines.
pdf.pageMode = PageMode.useOutline;
// set password 
pdf.setPassword("owner", "user");
```

Create new page
===============

Call method `addPage()` to add a page to the document. The Page object returned is used in later operations on the page.

```
   Page page1 = pdf.addPage();
```

To insert a new page before an existing page, call `insertPage()`. For example, to insert "page0" before "page1":
```
Page page0 = pdf.insertPage(page1);
```

Set page object
===============

Set attributes of the page object if necessary.
```
page1.setSize(PageSize.B5, PageDirection.landscape);
```

Page description
================

Perform drawing operations. Place text on the page. For details, please refer to "Graphics" chapter.

Save document to file or memory stream
======================================

`saveToFile()` saves a document to a file.
```
pdf.saveToFile("./test.pdf"); 

```
