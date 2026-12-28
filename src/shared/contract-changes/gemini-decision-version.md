# A Gemini decision model pick may name a version

The Decisions view (`inf:settings:decisions` and its four write answers) and `inf:settings:decisions:set` may now carry an optional `geminiModel` field naming which Google Gemini Decision version (`gemini-decision-1` or `gemini-decision-2`) answers when Gemini is chosen.
A home sends `geminiModel` only to a view that lists this change, and a view offers Gemini Decision 2 only when its home sends `geminiModel`.
To a view from before, a home leaves `geminiModel` out, and when `gemini-decision-2` is the active choice it hides that incompatible Gemini choice as auto and omits the Gemini row rather than labeling it Gemini Decision 1.
A write without `geminiModel` leaves the saved Google Gemini Decision version as it is.
