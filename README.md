## Webpack cache warning from `@next/mdx` during `next build` with MDX in App Router

This repository is a **minimal reproduction** for a webpack cache warning that appears when using the official `@next/mdx` integration in a Next.js App Router project during a production build.

The goal of this repo is to provide a clean, focused example that can be used when filing or debugging a Next.js issue.

**Status:** filed as [vercel/next.js#89753](https://github.com/vercel/next.js/issues/89753). It was closed on 3 September 2026 because a maintainer could not reproduce the warning with this repository, on Next.js 16.1.6 or on newer releases. A related pull request, [#90026](https://github.com/vercel/next.js/pull/90026), was still open on 25 December 2026. This repository is no longer maintained.

---

## Reproduction repository

Clone this repo (replace `<user>` with your GitHub username if you fork it):

```bash
git clone https://github.com/<user>/my-minimal-nextjs-issue-reproduction.git
cd my-minimal-nextjs-issue-reproduction
pnpm install
```

This app was created from:

- `npx create-next-app -e reproduction-template`
- App Router enabled
- MDX configured via `@next/mdx`
- A single MDX page under `app/messages/welcome/page.mdx`

No custom webpack configuration has been added beyond what is required to enable MDX.

---

## How to reproduce the warning

1. Ensure dependencies are installed:

   ```bash
   pnpm install
   ```

2. Run a production build:

   ```bash
   pnpm build
   # or
   pnpm exec next build --webpack
   ```

3. Observe the build output. The build **succeeds**, but webpack prints the following warning:

   ```text
   [webpack.cache.PackFileCacheStrategy/webpack.FileSystemInfo] Parsing of /.../node_modules/@next/mdx/mdx-js-loader.js for build dependencies failed at 'import(process.platform === 'win32' ? pathToFileURL(path) : path)'.
   Build dependencies behind this expression are ignored and might cause incorrect cache invalidation.
   ```

This warning is emitted on every production build as long as MDX is enabled in this way.

---

## Current vs expected behavior

**Current behavior**

- `next build` completes successfully.
- A webpack cache warning is printed for `@next/mdx`’s `mdx-js-loader.js`, indicating that webpack cannot fully analyze a dynamic `import(...)` expression and therefore may not correctly track all cache dependencies.

**Expected behavior**

- Using the official `@next/mdx` integration in a standard App Router project should not produce persistent webpack cache warnings in a clean production build.
- Either:
  - No warning is emitted at all, or
  - The loader is implemented in a way that allows webpack to properly analyze its dependencies without this cache warning.

From a user perspective, this repo shows that simply enabling MDX with `@next/mdx` in an otherwise default App Router project is enough to trigger the warning.

---

## Environment information

Example output of `npx --no-install next info` from this reproduction:

```text
Operating System:
  Platform: darwin
  Arch: arm64
  Version: Darwin Kernel Version 25.2.0: Tue Nov 18 21:03:25 PST 2025; root:xnu-12377.61.12~1/RELEASE_ARM64_T8122
  Available memory (MB): 16384
  Available CPU cores: 8
Binaries:
  Node: 25.2.1
  npm: 11.6.2
  Yarn: N/A
  pnpm: 10.28.2
Relevant Packages:
  next: 16.1.6
  eslint-config-next: N/A
  react: 19.2.4
  react-dom: 19.2.4
  typescript: 5.9.3
Next.js Config:
  output: N/A
```

If you adapt this repo or run it in a different environment, you can re-run:

```bash
npx --no-install next info
```

and paste the exact output into your bug report.

---

## Scope of the reproduction

- **Focuses on:**  
  - Build system / compilation  
  - MDX / content handling  
- **Stage affected:**  
  - Production build (`next build`)

Development mode (`pnpm dev`) and runtime behavior (rendered pages) are not the focus; they should work normally. The key point is the **persistent webpack cache warning during production builds** when using `@next/mdx` with MDX pages in the App Router.

