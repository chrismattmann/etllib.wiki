# Tutorial

Take a CSV (or TSV) with tens of thousands of rows and turn it into one JSON
file per row. That is the usual ETLLib path: convert, wrap, split. The files
are then ready for Solr (`poster`) or for
[tika-similarity](https://github.com/chrismattmann/tika-similarity/).

Python **3.9–3.13**. Install first: [Getting Started](Getting-Started).

This walkthrough uses an 11-column social-media schema (`pixstory`). Substitute
your own headers.

## 1. CSV → TSV

`tsvtojson` reads tab-separated files. If you have CSV, convert it. Any
tool that emits real tabs is fine; `csvkit` is one:

```bash
python3 -m pip install csvkit
csvformat -T data.csv > data.tsv
```

## 2. Column headers and encodings

`tsvtojson` does not guess header names from the first row. You pass a file
with one field name per line.

`conf/colheaders.conf`:

```
storyPrimaryID
storyID
userID
userPrimaryID
gender
age
title
narrative
media
accountCreateDte
interests
```

Header rules (see [Commands](Commands)):

- `name:` — optional column; skipped if the row is short
- `name*` — also copied to `id`

`conf/encoding.conf` is a list of encodings to try. `etl/encoding.txt` in the
source tree is a starting point:

```
utf-8
us-ascii
```

If none of them decode the whole file, `tsvtojson` falls back to `latin-1`
(every byte maps) and recovers UTF-8-that-was-read-as-latin-1 per field. That
is how mixed Computrabajo TSVs are handled.

Create two output directories:

```bash
mkdir -p aggregate-json json
```

## 3. `tsvtojson`

```bash
tsvtojson -t data.tsv \
          -j aggregate-json/aggregate.json \
          -c conf/colheaders.conf \
          -o pixstoryposts \
          -e conf/encoding.conf \
          -s 0.8 \
          -v
```

| Flag | Meaning |
|---|---|
| `-t` | input TSV |
| `-j` | output JSON (**must not already exist**) |
| `-c` | column-header file |
| `-o` | wrapper key in the JSON (`{"pixstoryposts": [ ... ]}`) |
| `-e` | encoding list |
| `-s` | near-duplicate Jaccard **threshold** (required, 0–1) |
| `-v` | verbose |

`-s` is easy to read backwards. A record is dropped only when it is **at least**
that similar to the current pivot, so a **higher** threshold **keeps more**.
`0.8` is a reasonable first try; `0.99` keeps almost everything.

Verbose output looks like:

```
['utf-8', 'us-ascii']
['storyPrimaryID', 'storyID', ...]
Deduping list of structs. Count: [10001]
After dedup. Count: [10001]
Near duplicates detection.
Filtered 0 near duplicates.
After near duplicates. Count: [10000]
Writing output file: [aggregate-json/aggregate.json]
```

Exact duplicates are removed first; then the Jaccard filter runs. Skip
duplicate **key** values with `-u someHeader`.

## 4. `repackage`

`cd` into the directory where you want the per-record files. `repackage`
writes `{id}.json` into the **current working directory**.

```bash
cd json
repackage -j ../aggregate-json/aggregate.json -o pixstoryposts -v
```

`-o` must be the same wrapper key you passed to `tsvtojson`. Each record needs
an `id` (from a `*` header, or a UUID `tsvtojson` already assigned).

`repackage` also flattens nested structs and, when Tika is available, cleans
HTML `body` fields. Output is one JSON document per row.

## 5. Optional: Solr

```bash
find . -name '*.json' | poster -u 'http://localhost:8983/solr/yourcore/update/json?commit=true' -v
```

Or skip the intermediate files with `repackageandpost`. See [Commands](Commands).

The Python 2.7 / csvkit-0.9.2 version of this tutorial is under
[Old](Old/Simple-ETLLib-Tutorial).
