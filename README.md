# FunCircle Question Packs

Public JSON content repository for the FunCircle Android app.

## Files
- `catalogue/packs.json` — catalogue consumed by the app.
- `packs/party.json` — first optional pack (30 questions).

## Raw URLs
- Catalogue: https://raw.githubusercontent.com/sanjeetkumarcse/funcircle-question-packs/main/catalogue/packs.json
- Party Pack: https://raw.githubusercontent.com/sanjeetkumarcse/funcircle-question-packs/main/packs/party.json

## Question format
Each pack is a JSON array. Each question contains `id`, `gameType`, `prompt`, `optionA`, `optionB`, `category`, `difficulty`, `packId`, `explanation`, and `tags`.
Supported game types in this pack: `truth_or_dare`, `would_you_rather`.
Truth and Dare items use the `tags` values `truth` and `dare`. Would You Rather items use `optionA` and `optionB`.

## Publishing rules
1. Validate JSON before committing.
2. Keep existing question IDs stable and globally unique.
3. Never reuse an ID for a different question.
4. Increment the catalogue pack `version` when publishing a changed pack.
5. Keep each question's `packId` equal to the catalogue `packId`.
