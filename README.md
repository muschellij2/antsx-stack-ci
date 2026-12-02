# antsx-stack-ci

Builds the ANTsX R stack from branches, with no release:

```
ITK ──> ITKR ──> ANTsRCore (+ ANTs) ──> ANTsR
```

The [`stack`](.github/workflows/stack.yml) workflow builds ITKR, then
ANTsRCore against that ITKR, then ANTsR against that ANTsRCore. It runs
`R CMD check` on ANTsRCore and ANTsR's test suite. Each package is built from
source in the run and handed to the next job, so r-universe and CRAN copies of
ITKR and ANTsRCore are never used.

## Choosing what to build

[`stack.env`](stack.env) names each piece:

| key | what | blank means |
|---|---|---|
| `ITKR` | `owner/repo@ref` | (required) |
| `ITK_REF` | ITK branch, tag or SHA | ITKR's own `itktag` |
| `ANTSRCORE` | `owner/repo@ref` | (required) |
| `ANTS_REF` | ANTs branch, tag, SHA, or PR `#1234` | ANTsRCore's own `antstag` |
| `ANTSR` | `owner/repo@ref` | (required) |
| `WINDOWS` | `true` / `false` | |
| `ANTSRCORE_CHECK` | `true`: R CMD check; `false`: only install | |

Two ways to run it:

- **Commit a change to `stack.env`** on `main`. The push runs the workflow.
- **Actions → stack → Run workflow** overrides any value for one run. Blank
  inputs take `stack.env`'s value. `keep` for ITK or ANTs ignores `stack.env`
  and uses the package's own pin.

Refs are resolved to commit SHAs once, at the start, so every OS builds the
same commits. The run's summary lists them, plus what each package reports
after it's built (for example `ITKR::itkTag()`).

## Time

Building ITKR from source takes about an hour on Linux and macOS, and hours on
Windows. It's cached per OS, R version, ITKR commit and ITK commit, so a rerun
that changes only ANTsRCore, ANTs or ANTsR skips it. ANTsRCore takes about
another hour.

## Current setup

Tests [ANTsRCore #233](https://github.com/ANTsX/ANTsRCore/pull/233), which
bumps `antstag` to ANTs `b53aad3` (the ANTs commit ANTsPy builds), against
ITKR `master` as it is: ITK `20edc269`, from the ITK 6.0 development line.
ANTs defaults to ITK 6, so ITKR stays on it. To try ANTs' own ITK 6 pin, run it
by hand with `itk_ref` set to `18d89fd6538769ac83d8e21ba0e10593c6c68751`.
