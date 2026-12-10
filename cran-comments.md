# cran-comments

## Submission

Update of aurora (0.1.12 is on CRAN) to version 0.1.13. Changes:

1. **R version.** `Depends` now states R (>= 4.2) instead of R (>= 4.1),
   because the hard dependencies 'plumber2' and 'waysign' require R >= 4.2;
   the previous declaration was too permissive.

2. **Generated Dockerfiles install aurora from CRAN.** The default of
   `aurora_dockerfile(aurora_source = )` is now `"aurora"` (the CRAN release)
   instead of a pinned GitHub tag, which was only a stopgap until the package
   was published.

3. **Author metadata.** Corrected spellings of author names, added ORCID
   identifiers, and added one author (Hortênsia Nunes Braz de Oliveira).
   The maintainer and the maintainer's e-mail address are unchanged; the
   given name is now spelled with its accent ("André Leite").

## Test environments

- Local: macOS (Apple Silicon), R 4.6 -- 0 errors | 0 warnings | 0 notes
- GitHub Actions: ubuntu-latest (R release, devel, oldrel-1), windows-latest
  (R release), macos-latest (R release) -- all OK

macOS is covered by the GitHub Actions macos-latest runner and the local
Apple Silicon check above.

## R CMD check results

0 errors | 0 warnings | 0 notes

No URLs redirect.

## Downstream dependencies

There are no reverse dependencies on CRAN.
