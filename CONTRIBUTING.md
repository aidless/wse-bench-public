# Contributing

Thanks for your interest in improving this repository.

## Scope

This is a research artifact. Changes that affect **research claims, statistics, or
paper text** are not accepted as routine pull requests: they need to be discussed in
an issue first, because a claim change requires re-running the evidence pipeline and
regenerating the manifest, not just editing prose.

Contributions that fit the ordinary flow:

- bugs in the code or the verification scripts
- reproducibility problems (a recomputation that fails, a missing dependency, an
  unclear instruction)
- documentation that contradicts the code
- additional tests and negative-control fixtures
- translation and formatting

## Getting set up

The offline audit needs no install:

```bash
git clone https://github.com/aidless/wse-bench-public.git
cd wse-bench-public
python3 demo.py
```

`requirements.txt` lists libraries the author's live generation scripts import
(torch, transformers, and the rest). Installing it does not turn this
repository into a package, and it is not required for the audit.

## Verifying your change

```bash
python3 demo.py
python3 tools/check_release_drift.py
```

Run `python3 -m pytest tests/ -q` with pytest installed. `scripts/run_ablation.sh` is not in this
release. A pull request that does not state how it was verified will not be reviewed.

## Claim-changing changes

Open an issue that states, in order:

1. the current claim and where it is stated (file and field)
2. the new evidence, and how it was produced (script, seed, environment)
3. what changes in the manuscript, appendix, or evidence manifest as a result

Research changes are landed only after the evidence recomputes and the manifests
match. Expect the review to ask for the recomputation output.

## Commit messages

One logical change per commit. Reference the issue. No unrelated reformatting in the
same commit.
