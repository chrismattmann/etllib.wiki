# Getting Started

Runtime: **Python 3.10–3.13**. CI on GitHub Actions covers that range.
Packaging is `pyproject.toml` (setuptools). The `libmagic` shared library is
required (`python-magic` is only the ctypes binding).

## libmagic

```bash
man libmagic    # should exist after install
```

macOS (Homebrew):

```bash
brew install libmagic
```

Debian / Ubuntu:

```bash
sudo apt-get install libmagic1
```

## Install ETLLib

```bash
git clone https://github.com/chrismattmann/etllib.git
cd etllib
python3 -m pip install -e .
```

That puts `tsvtojson`, `repackage`, `poster`, `repackageandpost`,
`translatejson`, and `similarity` on your `PATH`. Check:

```bash
tsvtojson -h
```

`translatejson` needs **hirlite**, which often fails to build on current
Python. It is an extra, not a required dependency:

```bash
python3 -m pip install -e ".[translate]"
```

For many-to-English at scale, use
[BigTranslate](https://github.com/chrismattmann/bigtranslate) / Pantogloss
instead. Tika (`tika>=1.13`) is a normal dependency.

Tests:

```bash
python3 -m pip install -e . --group=tests
python3 -m pytest
```

## Next

- [Tutorial](Simple-ETLLib-Tutorial) — CSV/TSV → aggregate JSON → one file per row
- [Commands](Commands)

Python 2.7, `bootstrap.py`, and buildout notes are under [Old](Old).
