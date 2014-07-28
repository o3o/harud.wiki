Initialize document object
==========================

First, create a new `Doc` class to create a  "document object". 

You can specify a user-defined error function ("error\_handler" here) in this step. 

After HPDF\_New() succeeds, you can call setjmp() for exception handling. (See the chapter of "Error Handling")
```

import std.stdio;

import harud;
void main() {
   void  errorCallback(uint error_number, uint detail_number) {
      writefln("err %x, %s, (num %x)"
            , error_number
            , getErrorDescription(error_number), 
            detail_number);
   }

   Doc pdf = new Doc(&errorCallback);

}

```

Set document object attributes
==============================

Set compression, encryption, page mode, and password if necessary.

```
    /* set compression mode */
    pdf.setCompressionMode(CompressionMode.all);

    /* set page mode to use outlines. */
    pdf.setPageMode(PageMode.useOutline);

    /* set password */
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

`saveToStream()` saves a document to a temporary stream. An application can get
the data saved by `saveToStream()` by invoking `readFromStream()`. The following code shows how to output the document to stdout.

    /* save the document to a stream */
    HPDF_SaveToStream (pdf);
    fprintf (stderr, "the size of data is %d\n", HPDF_GetStreamSize(pdf));

    HPDF_ResetStream (pdf); /* rewind the stream. */

    /* get the data from the stream and output it to stdout. */
    for (;;) {
        HPDF_BYTE buf[4096];
        HPDF_UINT32 siz = 4096;
        HPDF_STATUS ret = HPDF_ReadFromStream (pdf, buf, &siz);

        if (siz == 0)
            break;

        if (fwrite (buf, siz, 1, stdout) != 1) {
            fprintf (stderr, "cannot write to stdout", siz, wsiz);
            break;
        }
    }

Create next document
====================

If you want to create another document, call HPDF\_NewDoc(). HPDF\_NewDoc() creates a new document after revoking the current document.

    HPDF_NewDoc (pdf);

