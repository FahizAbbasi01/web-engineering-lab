# Rendering Notes — Lab 6

## Part A: the same page, four ways

Each route was refreshed twice about two seconds apart (ISR again after more than five
seconds), checked with View Page Source (Ctrl+U), then reloaded with JavaScript disabled.

| Route  | Is the time in View Source?                    | Does it change on refresh?                         | Does it work with JavaScript off?            |
| ------ | ---------------------------------------------- | -------------------------------------------------- | -------------------------------------------- |
| `/csr` | No: the source only has `Loading…` and a script | Yes, each load runs the script again in the browser | No: it stays on `Loading…`                  |
| `/ssr` | Yes: "Rendered on the server at …"              | Yes, the server builds new HTML on every request    | Yes                                          |
| `/ssg` | Yes: "Built at …"                               | No: it shows the build time until `build-static.mjs` runs again | Yes                              |
| `/isr` | Yes: "Regenerated at …"                         | Not within 5 s; after more than 5 s it is rebuilt with a new time | Yes                             |

**What this shows:** CSR is the only one where the HTML the server sends has no
content in it. The browser builds the content, so without JavaScript the page is
empty. SSR, SSG and ISR all send finished HTML. They only differ in when that HTML
is made: on every request (SSR), once at build time (SSG), or at most every 5
seconds (ISR).

## Streaming (`/stream`)

Network panel, `/stream` request:

- Time to first byte: about **1 ms** (the heading and first paragraph arrive at once)
- Total time: about **1.5 s** (the second paragraph arrives 1.5 s later)

Streaming helps when part of a page is quick to make and part of it waits on slow
data. The user sees the shell and the fast content straight away instead of a
blank screen until everything is ready.

## Hydration

With SSR or SSG the user sees content straight away, but buttons do nothing until
the framework's JavaScript downloads and *hydrates* the page, which means attaching
event handlers to HTML that already exists. The more JavaScript there is, the
longer the page looks ready but isn't. Islands reduce this cost by hydrating only
the interactive widgets.

## Choosing a strategy

| Page                          | Strategy                       | Why (freshness, speed, cost) |
| ----------------------------- | ------------------------------ | ---------------------------- |
| Blog post                     | **SSG** (or ISR if edited often) | The content rarely changes, so building it once gives the fastest, cheapest page, easily cached on a CDN and good for search. ISR picks up edits without a full rebuild. |
| Live stock-price dashboard    | **CSR** (or SSR shell + client updates) | Prices change every second, so any prebuilt HTML is stale at once. The browser fetches and updates prices continuously. It is a signed-in tool, so search ranking does not matter. |
| A user's account page         | **SSR**                        | It is personal to each user and must be up to date, so it cannot be built once for everyone. The server builds it per request with that user's data. The cost is server work on every visit. |

## Part B: the React app is CSR

After `npm run build` and `npm run preview`, View Source on the app shows the body as
only `<div id="root"></div>` plus a script tag. React builds the whole table in the
browser, which is exactly the `/csr` case from Part A: no content in the source,
and nothing on screen with JavaScript turned off.
