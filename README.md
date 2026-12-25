# EonDeed Web Kit

**Fudan University · Distributed Systems (SOFT620028) · Student ID 25263050046 · 陶莉**

[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](tsconfig.base.json) [![Git subtree](https://img.shields.io/badge/Git-subtree-23558A)](https://github.com/eondeed/web-kit)

[简体中文](README.zh-CN.md) · [Integration guide](https://docs.eondeed.com/en/) · [Website](https://www.eondeed.com) · [Explorer](https://explorer.eondeed.com) · [TypeScript SDK](https://github.com/eondeed/sdk)

The [website](https://www.eondeed.com), [block explorer](https://github.com/eondeed/explorer) and [desktop wallet](https://github.com/eondeed/wallet) share UI components, translations and formatting helpers here. Use [`@eondeed/sdk`](https://github.com/eondeed/sdk) for chain queries and their types.

```text
kit/                Language selection, formatting, shared copy and demo data
ui/                 Design tokens, logos and components, with the original SVGs in brand/
tsconfig.base.json  Shared TypeScript settings for all three applications
```

## Change a shared component

The explorer and wallet each include a copy of this repository under `packages/`. Both synchronize it with `git subtree`. Use a host application to run and test changes. The packages have no standalone app or public npm release.

1. Edit `packages/` in one of the applications. Run the application's checks, which include the shared tests, and commit your changes.
2. With write access, run `pnpm kit:push` to send the changes here. If Git reports `fetch first`, another application has pushed changes. Run `pnpm kit:pull`, reconcile the changes and push again.
3. Run `pnpm kit:pull` in the other application and repeat its checks.

A `catalog:` entry in a package's `package.json` takes its version from the host application's `pnpm-workspace.yaml`. Keep one copy of each dependency across the host and shared packages. Duplicate copies of React can break rendering. Duplicate copies of `@eondeed/sdk` can prevent the app from recognizing SDK errors.

## Colors and logos

The light and dark palettes in `ui/src/styles.css` take their colors from the logo.

- Use ink blue for the background or body text. Primary buttons use warm white in dark mode and ink blue in light mode.
- Reserve vermilion for the logo, dual signatures and the active navigation icon. Use the text color for focus rings so they do not resemble errors.
- Show ML-DSA-44 signatures in blue-gray and SLH-DSA signatures in vermilion. A receipt with one signature displays only the first mark. A receipt with two displays both.
- Pair a rose-colored error with an icon to distinguish it from the vermilion marks.

Use `Mark` from `@eondeed/ui` for the symbol alone and `Logo` for the horizontal lockup, which includes “恒契链” in Chinese. Keep the original proportions, leave at least one quarter of the symbol's height clear on all sides and omit outlines and shadows. Use only `Mark` at small sizes.

The website, faucet and explorer show the course credit in the top bar. The wallet shows it at the bottom left of the welcome, unlock and account setup screens and hides it after sign-in. The `CourseIdentity` component reads the course and student details from `ui/src/i18n/course.ts`. The original emblem image, `ui/brand/fudan-emblems.png`, comes from the [Fudan University identity system](https://www.fudan.edu.cn/bsxt/). Display only the blue emblem on the left.

## Layout and typography

Separate sections with one-pixel rules and full-width background changes. Keep headings large and bold. Put a field name on the left and its value on the right, with a rule between rows. Avoid nested cards and outlines on filled areas. Let text sizes respond to the window. When changing the base font size, headings or field rows, update `src/index.css` in all three applications.

Chinese headings use Noto Sans SC Bold, the same typeface as “恒契链” in the logo. Each app stores only the characters it uses in `src/fonts/heading.woff2`. If tests report missing characters, follow that app's font instructions to rebuild the subset.

## Languages

Keep application text in each app's `src/i18n/` directory and shared text in `kit/src/text.ts` and `ui/src/text.ts`. TypeScript derives the English dictionary shape from the Chinese one, so missing translations fail type checks. Tests in `kit/src/testing.ts` catch Chinese text outside the dictionaries.

The wallet and explorer initially use English. The website starts in Chinese. All three remember an explicit selection and ignore the system language.
