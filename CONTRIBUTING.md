# Contributing

One project per pull request. Link the canonical repository, state whether it covers end-to-end discovery, literature search, a domain model or a benchmark, and name the scientific field. For claims of autonomous discovery, link the runnable code, evaluation protocol and human-review evidence. Edit `data/catalog.json`, then run:

```bash
python scripts/build.py
python scripts/build.py --check
python -m unittest discover -s tests -v
```

`README.md` and `README.zh-CN.md` are generated; do not edit them by hand. Closed demos without inspectable artifacts are out of scope.
