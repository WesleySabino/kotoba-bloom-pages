# Kotoba Bloom on GitHub Pages

[Play Kotoba Bloom](https://kotoba-bloom.nihongogrove.top/) · [How to play](https://kotoba-bloom.nihongogrove.top/about.html) · [Game source and controls](https://github.com/WesleySabino/japanese-games/tree/main/02-kotoba-bloom) · [Asset credits](https://github.com/WesleySabino/japanese-games/blob/main/THIRD_PARTY_NOTICES.md)

This repository hosts the deployment workflow for Kotoba Bloom. The game and all contributions live in [Japanese Games](https://github.com/WesleySabino/japanese-games). Keeping the two Pages sites separate lets Kana Rain keep its own address and release schedule.

## Publish a new version

1. Merge the game changes into `WesleySabino/japanese-games` on `main`.
2. Open [Publish Kotoba Bloom](https://github.com/WesleySabino/kotoba-bloom-pages/actions/workflows/pages.yml) here and choose **Run workflow** on `main`.
3. Check the tested source revision in the run summary and the result of the deployment. Visit the game in a fresh tab, complete the first puzzle and verify offline reload.

The workflow checks out the game from the source repository, runs its unit tests and build, then checks the web and standalone editions in Chromium. Only `02-kotoba-bloom/dist/` goes to Pages. Changes to this repository's deployment workflow also trigger a release. Commits to the game repository alone do not deploy the game.

## Hosting

Keep the Pages source set to GitHub Actions and the custom domain set to `kotoba-bloom.nihongogrove.top`. The DNS record is a CNAME from `kotoba-bloom` to `wesleysabino.github.io`. Keep HTTPS enforced once the certificate is issued.
