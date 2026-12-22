---
name: archive_completeness_check
description: Cross-match an archive against its source catalogues before saying an item is absent or a sweep is complete, and recover or flag every gap found.
---

# Archive Completeness Check

## Build the source catalogue before judging completeness

- List every source that could hold the material before you answer, including the archive index, memo notes, per episode files in cloud storage, chat logs with the tool the material was written in, and any bulk data export.

- Treat the original chat logs as the primary catalogue for material the user wrote there, because memo notes are a temporary holding place and items can be missing from them without being missing altogether.

- Treat a bulk export as a fallible copy, because some responses can collapse to a single punctuation character on export even when the original text existed.

- Search by description, theme, and likely title variants when the user asks with a vague, misremembered, or voice slipped title, instead of searching the stated title alone.

## Cross-match and classify every gap

- Compare the source catalogue against the archive index item by item, matching on title variants, series relation, and episode count rather than on exact title alone.

- Check whether a numbered item belongs to the main work or to a sequel or spinoff before you record it, because a sequel episode indexed as a main work episode hides a gap in both series.

- Classify every unmatched item as archived, present in a source but not archived, present only in a corrupted export, or not found in any source you checked.

- Never answer that an item is not in the archive from the index or the memo notes alone, and never call a sweep complete while the classification still has unexamined sources.

## Recover and verify what you archive

- Recover missing text from the fullest surviving source, and look in the user's own posts inside a log when the assistant response in that log is missing or damaged.

- Check alternate holdings such as a research notebook's source list when an export is corrupted, and record that lead even when the text itself cannot be recovered yet.

- Read back each item you add, confirm its episode count and approximate length, and update the archive index in the same pass so the index never again claims what the archive does not hold.

- Archive a recovered item only on the user's instruction when the recovery changes what the archive contains, and report what you added before moving on.

## Report completeness honestly

- State the result as a count of items checked, items recovered, and items still missing, naming each still missing item and the sources you checked for it.

- List unrecoverable items explicitly instead of folding them into a general statement that the sweep is done.

- Describe a sweep as complete only when every source catalogue entry is either archived and read back, or named in the still missing list.

## Alternatives for better results

- Offer a partial cross-match over the most likely source first when a full sweep would be long, and say plainly that the answer is provisional until the remaining sources are checked.

- Offer to check one named item deeply, including corrupted exports and alternate holdings, when the user asks about a single work rather than the whole archive.
