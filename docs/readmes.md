# Writing a README

BirdLife Norge's READMEs follow [standard-readme](https://github.com/RichardLitt/standard-readme),
adapted as below. A section appears only when it has something to say.

## Three kinds

| Kind | Where | Logo and badges |
| --- | --- | --- |
| **Front page** | The root of a repository | Logo; badges if public |
| **Package or app** | `packages/<name>/`, `apps/<name>/` | No |
| **Folder** | Any other folder, such as `src/features/` | No |

The organisation's profile, [`profile/README.md`](../profile/README.md), has
no logo.

## Front page

In this order:

1. **Logo**, black on light themes and white on dark:

   ```html
   <picture>
     <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/birdlifenorge/.github/main/assets/birdlife-norge-logo-white.svg">
     <img src="https://raw.githubusercontent.com/birdlifenorge/.github/main/assets/birdlife-norge-logo-black.svg" alt="BirdLife Norge" width="96">
   </picture>
   ```

2. **Name, and one sentence** saying what it is and who it is for.
3. **Badges**, in public repositories only, at most three. Each answers a
   question a reader has: the licence, whether the build passes, where the
   documentation or API status is. No counts of stars, forks or downloads.
4. **About**: a short paragraph on what it does and why it exists.
5. **Getting started**, then **Usage**.
6. **Documentation**: links to the docs that go deeper.
7. **Contributing** and **Security**: links to the organisation's
   [`CONTRIBUTING.md`](https://github.com/birdlifenorge/.github/blob/main/CONTRIBUTING.md)
   and [`SECURITY.md`](https://github.com/birdlifenorge/.github/blob/main/SECURITY.md).
8. **Licence**.

## Package or app

The name and one sentence, then how to use it and where to read more.

## Folder

What belongs in the folder and the rules for it. Nothing else.

## Images

- The logo comes from [`assets/`](../assets/) in this repository, never a copy.
- Screenshots of our own product are welcome; they show what a repository does.
- Photos only with permission, and with the photographer's name.
- No stock photos and no AI-generated images.
- No BirdLife International graphics without an agreement.
- Every image has alt text that says what it shows.

## Writing

English, spelt the British way. State what is: no hedging, no history, no
plans. The first sentence says what the thing is.
