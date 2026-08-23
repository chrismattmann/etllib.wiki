# TSV to JSON

`tsvtojson` turns a tab-separated file into an aggregate JSON document. It is
the first step in the usual ETLLib path. Full flag list: [Commands](Commands).
Walkthrough: [Tutorial](Simple-ETLLib-Tutorial).

```bash
tsvtojson -t data.tsv -j out.json -c colheaders.txt -o employmentjobs -e encoding.txt -s 0.8
```

`-s` is required. A record is dropped only when it is **at least** that similar
to the current pivot, so **higher keeps more**.

The output file must not already exist. Wrapper shape:

```json
{
  "employmentjobs": [
    {"id": "...", "title": "...", "...": "..."}
  ]
}
```

Pass that file to `repackage -o employmentjobs` to split it.

The 2014 console dump of this page is under [Old](Old/TSV-to-JSON).
