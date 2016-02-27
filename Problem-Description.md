The assumption going into this is that SEC filings have a page break element in the HTML to separate one page from another. Also, the assumption is that there are *many* of these page break elements in each document, especially ones with multiple pages.

The Netflix (NFLX) 10-K uses the following in its HTML as page breaks:

```
<hr style="page-break-after:always">
```

The Medallion Corp (TAXI) 10-K uses the following:

```
<p style="page-break-before:always"></p>
```

Other filings may or may not use these. It is the goal of this tool to determine how many documents have page breaks and how many don't.

This is the general process that we'll use to come to a conclusion:

- Determine the types of page breaks that are used in different 10-Ks. It is the assumption here that there are more than one.
- Count how many of these occur in a single document. The tool should be able to take an SEC 10-K URL and return a count of the number of times page breaks occur.
- Pass a large `N` into the tool. Something like 1,000 documents and find out how many have 0, >1, >5, >10, etc. page breaks in them.
