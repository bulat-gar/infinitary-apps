# A Gemini decision model may be chosen by version

The Decisions view may carry `geminiModel`, the selected direct Google model; the settings write may carry it only for an explicit native Gemini pick.
Without that view field, a client offers only the existing Gemini row and omits the field on writes.
A V1-only view names its native Gemini row from its own V1 catalog even when V2 is serving on a newer home.
A home omits the field for older peers; their ordinary writes cannot reset its separately stored version, and a pre-Gemini peer continues to see the previous auto projection.
