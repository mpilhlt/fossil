# Accept `<div type="acknowledgment">` in the segmentation schema

Issue: mpilhlt/fossil#109

GROBID accepts both spellings of the acknowledgement annex type in segmentation training data, and `docs/guidelines.md` already says so, but `schema/grobid.training.segmentation.rng` only enumerated the British `acknowledgement`. Documents with the American `acknowledgment` therefore failed validation.

## Change

- `schema/grobid.training.segmentation.rng`: added `acknowledgment` as a further value of `div/@type`, next to `acknowledgement`.
- `docs/schema/grobid.training.segmentation.rng`: regenerated with `uv run python scripts/build-schema.py`.

## Check

Validated a minimal segmentation TEI document against the flattened schema with `lxml`: `acknowledgement` and `acknowledgment` validate, a misspelling (`acknowledgemnt`) is still rejected.
