# Contributing to Preprint Zero

Start from a current checkout. Read these instructions and the [research catalogue](README.md). Compare the proposed work with the existing entries and directories to decide whether it is new or a revision. Preserve the archive’s simple file layout and Markdown style.

## Prepare the contribution

- Place new work in `YYYY/NNN-short-title/`. Use the year of first posting, the next number within that year (starting at `001`) and a short, lowercase, hyphenated title.
- For a revision, reuse the original directory and catalogue entry. Keep the first-posted date and preserve existing links where possible.
- Use an existing manuscript as supplied, preferably a PDF when available. If the project needs a report, prepare one from its findings. Add code, LaTeX sources, data or other supplements when they help readers understand or reproduce the work.
- Check the manuscript and its summary against the underlying findings. Preserve limitations and distinguish established results from conjectures.

## Update the catalogue

In the root `README.md`, list years and entries newest first. Replace the empty-year note when adding the first entry. Link the title directly to the manuscript, give the first-posted date and briefly describe the contribution.

```markdown
- **[Title](YYYY/NNN-short-title/manuscript.pdf)** · YYYY-MM-DD

  A sentence describing the finding. [Code](YYYY/NNN-short-title/code/)
```

Use relative links to the actual files or directories for supporting materials. If the work later appears on ePrint, arXiv or another platform, add that link to the same entry.

## Review before release

Open the manuscript and supporting files, and check every new or changed link. Confirm that the proposed files respect confidentiality, co-author permissions and any responsible disclosure timetable.

Present the files and catalogue changes to Martin Feussner in a private workspace. Obtain his explicit approval before making the work public, including through a push or pull request to a public repository.
