# ASIACCS 2027 submission package

This directory contains an anonymous ACM `sigconf` review version of the paper.

## Build

Run the following command from this directory:

```powershell
latexmk -pdf -interaction=nonstopmode -halt-on-error paper.tex
```

The compiled review PDF is `paper.pdf`.

## ASIACCS-specific checks completed

- Anonymous ACM `sigconf` two-column layout (`acmart`)
- No author, affiliation, or acknowledgement information in the submitted source
- ACM reference format and CCS concepts included
- Required `Open Science` appendix included
- `Ethical Considerations` appendix included for the safety-sensitive smart-home study
- Figure descriptions added for the figures used by the paper

## Before HotCRP submission

1. Replace the placeholder Open Science statement with a working anonymous artifact URL, or revise it to accurately state why no artifact can be released.
2. Verify that every author has an ORCID configured in their HotCRP profile.
3. Select the most appropriate ASIACCS track and declare all conflicts of interest.
4. Independently check the bibliography metadata: ACM BibTeX emits warnings for several entries that omit publisher, address, page, or related fields.
5. Recheck double-blind status if a preprint, repository, artifact, or project page is made public.
6. Confirm that the latest conference instructions still require this exact review layout before upload.
