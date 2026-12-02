# Backlist Search (prototype)

One HTML file, no install, no server, no internet. Open `backlist-search.html` in Chrome, Edge, Safari or Firefox and drag in the backlist .xlsx. The file is read in the browser and never uploaded anywhere.

## What it does
- Finds the header row on its own (the BookScan export has a report banner above it) and works out what each column is: title, author, BISAC, keywords, description, sales and so on.
- Keyword search across Title, Author, BISAC 1–3, Keywords, Keynote and Book Description, ranked with BM25 and weighted by column (a title match counts more than a description match).
- Handles word forms (hike/hiking), typos ("dystopain"), prefixes ("Span" matches Spain and Spanish) and editable synonym groups (WWII = Second World War).
- Search syntax: `"civil war"` for an exact phrase, `-memoir` to exclude, `author:king` / `title:gatsby` / `keyword:` / `bisac:` / `description:` to target a column.
- Filters for Subject, BISAC category, Format, Publisher and publication year.
- Groups editions (hardcover, paperback, etc.) into one result, with a per-edition table of sales.
- Sort by relevance, any sales column, or publication date. Export the current results to CSV.
- Column weights and synonyms are under Settings and saved in the browser.

Measured on the real file (5,639 rows): about 2 s to open, under 20 ms per search.

## Known limits
- It's keyword search, not meaning search. "spain" also finds Spanish-*language* editions, and "novels about loss" won't find "grief" unless a synonym line links them.
- Settings live in each person's browser, so they aren't shared across the team.

## Possible next steps
1. Semantic search: compute embeddings for each description once and ship them alongside the HTML.
2. Pinned shared synonym list, maintained by the editorial team.

`data/` holds the sample export for testing. Keep it out of any git repo.
