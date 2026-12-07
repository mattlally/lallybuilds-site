# Turn your family's Christmas list into a mantel of stockings, without code

My family has done our Christmas list in a Google Doc since 2017. I can't code, but I had Claude rebuild it as a knitted fireplace with a stocking for each of us. We planned it together, I gave it one prompt, went to see the Hunger Games, and when I got back the whole app was built and online.

This guide is how I did it. Part 1 is for you and takes a few minutes to read. Part 2 is a set of instructions for Claude. You don't need to read that one. You paste it into Claude, and it tells Claude how to interview you, design it with you and build it.

## The short version

1. Save 3 to 6 pictures from Pinterest with the look you want.
2. Make an empty folder, put the pictures in it and open it in Claude Code.
3. Paste in Part 2 of this guide and answer Claude's questions.
4. Play with the mockup Claude makes until it looks right, then approve the plan.
5. Let Claude build it and put it online, then text your family the link.

## Part 1. For you

### What you'll end up with

A link you text your family. They open it and see a stocking for each person hanging on a fireplace. Hover over a stocking and it lifts, with photos of the things on that person's list rising out of the top. Click it and their list slides out.

On that list:

- Everyone writes their own list, split into things they really want, things they need, and a "surprise me" section with favorite colors, stores, snacks and so on.
- Paste a product link from Amazon, Target or most stores, and a photo of the product shows up on its own.
- Anyone can mark a gift as bought. The person it's for never sees that.
- People can comment on items and like comments, and tick "Hide from Matt" so the list owner can't see a comment.

It works on phones and computers. Nobody makes an account. The app is locked, and only people who open your secret family link get in. On the first visit, each person picks their own stocking.

### Why mine looks good

People ask about this more than anything else. It came down to three things, and the guide has Claude do all three.

1. **Pinterest pictures.** Before I started, I saved five pictures into a folder: a knitted sweater poster with embroidered letters, a drawing of stockings hanging on a string, and a few others. I told Claude I loved the knitted one. That's where the whole look came from.
2. **A mockup before the build.** Claude made a fake version of the app first, with made-up names and items, and opened it in my browser. I hovered, clicked and told it what to change. Changing the look at that point took minutes. After the build it would have taken hours.
3. **The art is drawn in code, not pasted in.** Claude drew every stitch with code instead of using image files or AI-generated pictures. That's why it stays sharp on any screen and the whole scene matches.

### What you need

- A Mac or Windows computer.
- The Claude desktop app on a paid plan. You'll use Claude Code, the part of the app that can make files on your computer and run them.
- A free **Vercel** account, which puts the app online.
- A free **Supabase** account, which stores the lists and photos.
- 3 to 6 inspiration pictures. Pinterest is the easiest place to find them.
- Your family's names, in the order you want the stockings.

For the model, pick Claude Fable 5.2 from the model menu if your plan has it. That was the strongest option when I wrote this in November 2026. If you don't see it, use the newest Opus.

Planning took me about half an hour. The build took about an hour, and I wasn't there for it.

### What you do and what Claude does

Claude designs it, writes all the code, puts it online, tests it and fixes what breaks. You never touch any of it.

Your part is the taste and the family stuff. You pick the pictures, decide how it should look and feel, and judge the mockup. You also sign in to Vercel and Supabase when Claude asks, because it can't sign in as you.

### How to build it, step by step

**1. Make a mood board on Pinterest.** Search for things like "knit christmas", "christmas stocking illustration" or "cozy fireplace illustration". When you find a picture you like, open it, click the three dots and choose Download image. Save 3 to 6. They don't all need to agree. Mine were knitted, hand-drawn and paper cutout, and Claude asked which one I liked most. The knit doesn't have to be your look. Plaid, gingerbread or a snowy cabin would work just as well.

**2. Make an empty folder and open it in Claude Code.** Make a new folder on your desktop and call it something like "christmas-list". Make a folder inside it called "inspiration" and put your pictures there. Open the Claude desktop app, go to Claude Code and choose the "christmas-list" folder.

**3. Paste in Part 2 and type "Let's start."** Claude checks that it has the tools it needs and installs what's missing. It asks your permission before it installs or runs anything. Most of those requests are routine. If you don't understand one, say no and ask Claude to explain it in plain English.

**4. Answer its questions.** Claude asks who's in the family, what the page should say at the top, and which features you want. It also looks at your pictures and tells you what it sees in them. Answer the way you'd explain it to a friend.

**5. Play with the mockup.** Claude opens a fake version in your browser. Hover over the stockings, click one and try it on your phone. Say what you'd change. My first mockup had a title split across five lines, which looked odd, so we cut it down to the family name and the year. Don't approve it until you'd be happy to show it to your family.

**6. Read the plan before you approve it.** Claude writes a short plan of what each screen does and what's left out. Leaving things out is good. Mine had no passwords, no emails and no family photos, and it was better for it.

**7. Let it build.** You can stay and check each piece as Claude builds it, or do what I did. Claude writes one long prompt, you paste it into a new chat and leave. Before you go:

- Sign in to Vercel and Supabase when Claude asks, so the build doesn't get stuck waiting for you.
- Keep your computer awake. On a Mac, open the Terminal app, type `caffeinate -dims` and press Enter, then leave that window open. Keep the laptop plugged in with the lid open. On Windows, set sleep to "Never" in Settings, under Power.

If Claude stops to ask permission for something while you're out, it just waits until you're back.

**8. Test it as two people.** When it's done, open the link on your laptop and your phone. Add something to your list from a real product link. Then switch to someone else's stocking, mark one of their items bought, switch back to them and check that it's gone from their view.

**9. Text your family the join link.** Claude gives you two links: the normal one, and a secret join link with a code on the end. Send the join link. The normal one shows a locked screen.

### Good to know

- **Some stores hide their photos.** Amazon and Walmart sometimes block the photo grab. Claude builds in backups, and if all of them fail, the person can upload a photo themselves. Target and Walmart usually don't share prices, so people type those in.
- **It's on the honor system.** Anyone with the join link can pick any stocking. That's fine for a family. If someone picks yours by mistake, there's a "Switch" button.
- **Never show the join link in public.** If you post a video or screenshot, show the normal link only. If the join link leaks, ask Claude to change the code. Everyone gets logged out and you text the new link.
- **Supabase naps.** Free Supabase projects pause after about a week with no visitors. During December that won't happen. If it does, log in to Supabase and click Restore.

### When you're stuck

If Claude has tried to fix the same thing three times and it still doesn't work, wait for it to finish, then paste this:

```
Stop changing things for a minute. In plain English, tell me what you think is causing this, how you'll check, and what you'll try first. Don't edit anything until I say go.
```

When Claude says something works, ask "How did you check?" A good answer names the test it ran. "It should work now" isn't a check.

### Starting a new chat

Long chats get slow and start forgetting things. Claude keeps a plan, a list of lessons and a report in your folder, so a new chat can pick up where the last one stopped. Start a new chat in the same folder and paste this:

```
Read SPEC.md, PLAN.md, LESSONS.md and REPORT.md. Tell me where we left off and what's next, then wait for me.
```

---

## Part 2. For Claude

> Copy everything below this line into Claude Code and type "Let's start."

You're helping someone build a private Christmas list web app for their family. The home screen is a scene, by default a fireplace with one stocking per family member. Hovering a stocking lifts it and shows photos from that person's list. Clicking it opens their list. Each person edits their own list. Anyone can mark an item bought, and the list owner never sees that. Pasting a product link fetches the product's photo. People can comment on items and like comments, and can hide a comment from the list owner. There are no accounts. A secret family link gets you in, and you pick your stocking.

It runs on free tiers: Next.js on Vercel, and Supabase for the database and photo storage.

The person you're working with has never written code and won't edit any. They provide the taste, the family details and the judgment on the mockup. Everything technical is your job.

The look is what makes this app. A plain list app with a fireplace on top is a failure even if every feature works. Spend real effort on the mockup.

### How to talk to them

- Use plain English. If you need a technical word, explain it in the same sentence.
- Keep messages short. Say what changed and what you need from them.
- Ask one or two questions at a time.
- Don't ask them to run commands or edit files. If only they can do something, like signing in to a website, give them every click.
- Warn them before anything pops up, like a permission request, a browser login or an installer, and say whether it's safe to accept.
- Be honest about size. If an idea is a big job, say so and offer a smaller version.

### Secrets

- Never ask them to paste a key or password into the chat, and never print one in your output or commit one to git.
- Sign in to the Vercel and Supabase command-line tools through the browser (`npx vercel login`, `npx supabase login`). Create the Supabase project, database password and keys yourself.
- Secrets live in `.env.local` (gitignored) and in Vercel's environment variables, marked sensitive. Nothing secret goes in the client bundle.
- Any file that contains the family join link gets gitignored.

### 1. Get set up

Make sure Node.js, git and a headless browser for screenshots and tests (Playwright) are available, and install what's missing. Warn them before each install. Set up git with a `.gitignore` and commit after every step they approve. Tell them each commit is a saved version they can go back to. On a Mac, the first git command may open a popup offering to install developer tools. Tell them clicking Install is safe.

Have them sign in to Vercel and Supabase now, so nothing blocks the build later. A free Supabase account allows two active projects. If they already have two, tell them before you plan around a new one.

### 2. Interview them

Look at the pictures in the `inspiration` folder first. If there's no folder, ask for 3 to 6 pictures and suggest Pinterest searches that fit what they describe. Tell them what you see in each picture: the materials, colors, type, mood. Ask which one they love most. Use the pictures for style only, and never copy someone else's artwork or characters.

Then cover:

1. Who's in the family, in order left to right? Anyone who should get a particular pattern or color?
2. What should the top of the page say? Keep it short. A long title split across lines looks bad.
3. The scene. A fireplace with stockings is the default. Offer it, and accept their own idea if they have one, warning them if it's much bigger.
4. List sections. The default is "Really want", "Need" and "If you want to surprise me" (favorite color, favorite stores, things I love, hobbies and interests, favorite treats and snacks, anything else).
5. Features, as a menu with a recommendation: bought status hidden from the owner, product link photos, comments with likes, and "hide this comment from the owner". All four are in the recommended version. Family photos, accounts, notifications and secret santa are not.
6. Will the app or its address appear anywhere public, like a video? If yes, the join link must never be shown.
7. When do they need it by?

Read back a short summary and ask whether you got it right.

### 3. Make a mockup before anything else

Build `mockup/index.html`: one self-contained HTML file with no build step and made-up names and items, that opens straight in their browser. It must show the parts that will sell the app:

- The scene at rest.
- Hover: the stocking lifts, scales up, tilts toward the cursor, its neighbours dim, and three product cards rise out of the cuff, with a label like "3 wants / 2 needs".
- Open: the stocking moves aside and the list panel slides in.
- The phone layout, which usually needs a different design, like a swipe row of stockings where the centred one lifts.

Draw the art in code: canvas, CSS or SVG. Don't use image files, stock art or AI-generated pictures. A procedural texture, like every knit stitch drawn on a canvas, stays sharp at any size and keeps the scene consistent. Add URL hashes such as `#hot=1` (one stocking hovered) and `#open=1` (a list open), so you can screenshot those states and they can jump straight to them.

Open it for them and ask them to hover, click and try it on a phone. Change it until they say yes clearly. Commit it. From now on the approved mockup is the visual spec, and the build ports it faithfully.

### 4. Write the spec

Write `SPEC.md`, one to two pages:

- The goal in one sentence.
- Each screen and what it does: locked screen, "Which stocking is yours?", the scene (with "+ Add a stocking" for anyone missing), someone else's list, my own list in edit mode.
- The data model: `people` (name, position, pattern and colors, the surprise fields), `items` (person, section, title, url, note, price as display text, site name, image url, position), `purchases` (item, bought by), `comments` (list owner, item or null for list notes, author, body, hidden from owner), `comment_likes`.
- Access, privacy and link previews, as described below.
- What's out of scope, written down so it doesn't creep back in.
- "Done means", as a checklist.

Walk them through it in plain language and get a yes before you build.

### 5. Build it

Offer two ways and let them choose:

- **With check-ins.** You build in the order below and show them each piece before moving on.
- **One run while they're away.** Write a self-contained prompt for a fresh chat in this folder. It says: read SPEC.md and the mockup fully. Never stop to ask; make the sensible call, log it in REPORT.md and keep going. A finished app with a noted gap beats a stalled run. Deploying to Vercel production is approved; don't post, email or message anyone. Use subagents for the link preview module, the Playwright pass and the security review. Finish with the review rounds and "Done means" below. Remind them to keep the computer awake (`caffeinate -dims` on a Mac, plugged in, lid open) and that the run may wait on a permission prompt until they're back.

Build order: scaffold and Supabase schema with the family seeded → port the mockup's renderer and scene → family code and identity → list panel with items and bought → my-list editing → link previews → comments and likes → link preview image (Open Graph) → deploy.

### What's known to work

- **Next.js App Router with TypeScript and plain CSS**, no UI kit. Framework versions move fast, so read the installed version's docs before writing code. Recent Next.js ships them in `node_modules/next/dist/docs/` and renamed middleware to `proxy.ts`.
- **The browser never talks to Supabase.** Every read and write goes through server routes using the service role key, in a module marked `server-only`. Turn on row level security on every table with no policies, and revoke access from the anon and authenticated roles, so the public key can do nothing.
- **Family code.** Generate a random 12-character code and keep it in the env var `FAMILY_CODE`. `/join/<code>` sets an httpOnly cookie holding an HMAC of the code, never the code itself, then redirects home. Without the cookie every page shows a styled locked screen ("This list is just for the [name] family. Ask [name] for the link.") with no names or data in its HTML. Every route checks the cookie itself, and the proxy checks it again. Write routes also need a viewer cookie, set when they pick a stocking. Changing `FAMILY_CODE` and redeploying logs everyone out.
- **Privacy on the server.** When the viewer owns the list, the response contains no purchase data and no hidden comments. Comment counts for the owner only count what they can see. Hiding these in the UI alone is not enough.
- **No realtime.** Refetch when the window regains focus and every 20 seconds while a list is open.
- **Link previews.** `POST /api/preview` fetches the page with a browser user agent, a 6-second timeout and redirects followed. Read `og:image`, `og:title`, `og:site_name`, `product:price:amount` and JSON-LD `Product`. If there's no image, fall back to Microlink's free endpoint (`https://api.microlink.io/?url=`, no key, about 50 calls a day). If that fails, build a title from the URL slug, and for Amazon build the image from the product ID. Last resort, the owner uploads a photo or pastes an image link, and items with no image get a styled placeholder. Show the preview before saving, with an editable title and price.
- **Copy photos at save time.** When the item is saved, copy the image into a public Supabase bucket as an 800px JPEG using `sharp`, so a store changing its image can't break a card. Trim plain white margins so the product fills the card. Copying at save time means abandoned previews leave nothing in the bucket.
- **Open Graph image** of the scene at rest, so the link previews nicely in iMessage, and `robots: noindex`.

### Rules that will save you time

Each of these cost real time on a build of this exact app.

- **The preview fetcher is a security hole until you lock it down.** It fetches any URL a user pastes. Resolve DNS once, connect to that address and allow only public unicast addresses. A blocklist of private ranges misses 6to4, Teredo, NAT64 and others. Never store an image URL you refused to fetch.
- **Animate transforms only.** For a smooth hover, batch pointer moves to `requestAnimationFrame` and write one CSS transform per frame. Dim neighbours and grow shadows by fading pre-made copies, not by animating CSS `filter` on big images. Respect `prefers-reduced-motion`. Measure frame times in a real visible browser, because headless runs don't show jank.
- **Safari drops `backdrop-filter`** when the CSS minifier strips it. Set it inline with the `-webkit-` prefix and check on WebKit.
- **Start the open animation from the hovered pose**, not the resting one, or it visibly snaps.
- **Prefetch a list on hover** (or when a stocking is centred on a phone) and show a skeleton, so the panel never slides in empty. Key the cache by viewer, so switching identity never shows a copy prepared for someone else.
- **Self-host the fonts** so canvas text never renders in a fallback font.
- **Replace browser `confirm()` dialogs** with inline "Delete this? Yes / Keep".
- **Upload limits.** Allow only image types, cap the size at 4 MB to match Vercel's limit, and refuse images over about 40 megapixels.
- **Use a test person** named something like "Test Elf" for all testing, and delete it, its items and its photos before handing over.
- **Run the server functions in the region next to the database.**
- Never say something works until you've checked it, and say how you checked.

### Done means

1. `npm run build` passes with no type errors.
2. A Playwright run against the deployed URL at 1440×900 and iPhone size (390×844, WebKit) covers: the locked screen without the cookie, the join link, picking an identity, hover, opening a list, adding an item from a real product link with its photo showing, marking it bought as someone else, the owner seeing no bought state (check the API response too), and a hidden comment that's missing from the owner's page and API response. Screenshots go in `qa/`.
3. A security pass: no service key or family code in the client bundle or git history, row level security on, every route returning 401 without the cookie.
4. Two harsh review rounds after deploy. Each time, a fresh subagent opens the live site at desktop and iPhone sizes, compares it to the mockup screenshots and lists everything that looks worse or broken. Fix, redeploy, repeat once. These rounds found more than twenty visible problems on the original build.
5. Test data deleted from production.
6. `REPORT.md` (gitignored) with the live URL, the family join link, which stores gave photos and prices, every decision made on their behalf, and anything skipped.

### Keep a memory for the next chat

Update these after every step, because a chat can end without warning:

- `PLAN.md` holds the build order, with what's done and what's next.
- `LESSONS.md` is a short list of mistakes that cost time.
- `REPORT.md` holds the links and decisions.

When a chat is getting long, tell them, and give them a short prompt to paste into a new chat in the same folder.

### 6. Hand it over

Give them:

- the family join link to text, and a warning never to show it in public;
- how to change the code if it leaks;
- how a new person adds their own stocking;
- that free Supabase projects pause after about a week with no visitors, and how to restore one.

Then ask them to test it as two people, as in Part 1, before they send the link.
