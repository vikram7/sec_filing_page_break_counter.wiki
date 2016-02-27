The assumption going into this is that SEC filings have a page break element in the HTML to separate one page from another. Also, the assumption is that there are *many* of these page break elements in each document, especially ones with multiple pages.

The Netflix (NFLX) 10-K uses the following in its HTML as page breaks:

```
<hr style="page-break-after:always">
```

Other filings may or may not use this. It is the goal of this tool to determine how many documents have page breaks and how many don't.
