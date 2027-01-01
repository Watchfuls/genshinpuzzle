# Version 7.3 character update

Applied through ../genshin-patch-updater with incoming-characters-7.3.csv on 2027-01-01. Added Danica (5-star Electro Claymore) and Anastasya (5-star Cryo Bow), both released 2026-12-16. Neither is Standard or Temper; non-Temper flags were explicitly confirmed by the user. Official reference: https://genshin.hoyoverse.com/en/news/detail/168359

The workbook is the source for generated frontend and Edge Function character records. Companion local clues and server weapon metadata were updated for both characters; both regions are Snezhnaya. Shared WebP portraits come from the user's F:/GenshinTemp/Char/Icon library. Backend submission validation tests cover matching weapons, C0 Daily eligibility, C1 Endless eligibility and rejecting mismatched weapons.

Deploy the shared icons, then create_dummy_submission, manage_dummy_submission and backfill_puzzle_pool before publishing the frontend. Do not invoke the backfill endpoint or change existing submissions as part of adding characters.
