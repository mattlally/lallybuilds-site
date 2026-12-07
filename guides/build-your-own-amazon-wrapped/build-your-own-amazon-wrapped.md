# Build your own Amazon Wrapped, without code

I'd have told you I barely use Amazon. Then I had Claude build Stacked, an app that takes my Amazon order history and drops a box on my front porch for every single thing I ordered. I can't code. Claude wrote all of it, and my job was telling it what looked wrong.

> **Just want to see yours?** Use mine. Stacked is free at https://stackedwrapped.vercel.app. It runs in your browser and never uploads your orders. You still need your data from Amazon, and the steps for that are below.

This guide is for building your own version, with your own idea of how a year of shopping should look. Part 1 is for you and takes a few minutes to read. Part 2 is a set of instructions for Claude. You don't need to read that one. You paste it into Claude, and it tells Claude how to interview you and build it with you.

## The short version

1. Ask Amazon for your order history. Do this first, because it's the only part you wait on.
2. Make an empty folder and open it in Claude Code.
3. Paste in Part 2 of this guide and tell Claude what you want your year to look like.
4. Let Claude build it around a made-up family's orders while you wait for Amazon's email.
5. Drop your real zip in and see your year.

## Part 1. For you

### What you'll end up with

A page on your computer. You drop in the zip file Amazon sends you, and your year shows up as one big picture of everything you bought. Then it plays your year back like Spotify Wrapped, one card at a time: how many things you ordered, when you shop, your busiest month, the thing you keep reordering, what you sent back. Any card saves as a picture you can post.

The picture is up to you. Mine drops a box for every item, bigger boxes for pricier things, stacked single file next to real landmarks so you can see how tall a year gets. Yours could be a mountain of receipts, a city skyline or a shopping cart that never stops filling. If you can't decide, Claude starts with the stack of boxes.

It runs on your computer and nothing gets uploaded anywhere. If you want to send it to your family later, Claude can put it online at the end.

### What made mine work

1. **One picture anyone gets.** A stack of boxes standing next to the Space Needle says more than a spending chart ever will. Pick one picture and let it carry the whole year.
2. **It reads Amazon's real file.** The export has traps. The times are in the wrong time zone, refunds show up more than once, and Whole Foods groceries are mixed in with your deliveries. Part 2 tells Claude about each one so your numbers come out right.
3. **The cards roast the habit, never the person.** Each card is one short line and one picture. A teaser card plays before the big reveals, like your Amazon personality and the thing you've ordered most.

### What you need

- A Mac or Windows computer.
- An Amazon account with orders on it. I built mine on a US amazon.com export, so that's what this guide expects.
- The Claude desktop app on a paid plan. You'll use Claude Code, the part of the app that can make files on your computer and run them.
- A free **Vercel** account, but only if you want to put it online at the end.

For the model, pick Claude Fable 5.2 from the model menu if your plan has it. That was the strongest option when I wrote this in December 2026. If you don't see it, use the newest Opus.

Start smaller than mine. Stacked took several long builds over a few days, because it has a 3D porch, landmarks at true scale and a story of up to twelve cards. None of that was in the first version. Mine started as just the boxes. Claude will tell you how big your idea is before it builds anything.

### What you do and what Claude does

Claude writes all the code, makes up a fake family to test with, builds the app, checks it and fixes what breaks. You never touch any of it.

Your part is getting the data from Amazon, deciding what your year should look like and saying what looks wrong. You also decide what's OK to post.

### Get your data from Amazon first

1. On a computer, open Amazon's Request Your Data page: https://www.amazon.com/hz/privacy-central/data-requests/preview.html. Sign in if it asks.
2. In the dropdown, pick **Your Orders**. It's the only one you need.
3. Click **Submit Request**.
4. Amazon emails you to make sure the request came from you. Open that email and confirm it. Amazon doesn't start until you do.
5. Wait for a second email saying your data is ready. Mine came in a couple of hours. Amazon says it can take a few days.
6. Download the zip from that email. Don't unzip it.

You don't have to wait for it to start building. Claude builds with a made-up family's orders in the same format as Amazon's file, and yours goes in at the end.

### How to build it, step by step

**1. Make an empty folder and open it in Claude Code.** Make a new folder on your desktop called something like "amazon-wrapped". Open the Claude desktop app, go to Claude Code and choose that folder.

**2. Paste in Part 2 and type "Let's start."** Claude checks that it has the tools it needs and installs what's missing. It asks your permission before it installs or runs anything. Most of those requests are routine. If you don't understand one, say no and ask Claude to explain it in plain English.

**3. Tell it what your year should look like.** Claude asks what picture you want, who shares your Amazon account and which cards you want in your story. If your family is on one account, say so. Mine is, and the app splits the year by who each package went to. That's how I found out who really buys the most.

**4. Read the plan before you approve it.** Claude writes a short plan of what the app does and what's left out. Leaving things out is good. You can add more in a second round.

**5. Play with the fake family.** Claude makes up a family with a year and a half of orders, in Amazon's exact format, and builds the app around them. Drop their file in, watch the picture, play the story. Say what you'd change. Changing the look now takes minutes. Later it takes hours.

**6. Drop in your real zip.** When Amazon's email comes, put the zip in the "my-data" folder Claude makes for you and tell Claude. Claude checks it with a small program that prints totals only, so your actual orders never get pasted into the chat. Then open the app and drop your zip in.

**7. Check the numbers before you post anything.** Does the total sound right? Does your busiest month make sense? If a number looks off, ask Claude where it came from. It should be able to name the exact column in Amazon's file.

**8. Put it online, if you want.** Claude can put it on Vercel for free so your family can drop in their own zips. Built the way Part 2 says, the app reads the zip inside each person's browser and never sends it anywhere, online or not.

### Good to know

- **Your year stops around the day you asked.** Amazon's file ends near the date of your request, so this year looks a little short. Claude labels it "so far" with the last date, so nobody thinks you stopped shopping in November.
- **Whole Foods counts.** If you scan your Prime code at Whole Foods, those groceries are in the file. Mine shows them as little cans and cartons beside the stack instead of in it. You decide what yours does.
- **One account is often a whole household.** The file says who each package was shipped to, so the app can split the year by person. It also merges names written two ways, like Matt and Matthew.
- **Anything Claude opens goes into your chat.** That's why Part 2 has Claude check your file with programs that print totals instead of your orders. The app itself reads the zip in your browser and sends it nowhere.
- **Look at every card before you post it.** Product names are the funny part and sometimes the embarrassing part. Part 2 keeps addresses, card numbers and order numbers off the cards, and leaves names and money off unless you turn them on.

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

### If you'd rather skip the build

That's fine. Stacked already does all of this, free, at https://stackedwrapped.vercel.app. Get your data from Amazon with the steps above, drop the zip in and watch your year stack up. It runs in your browser and never uploads your orders.

---

## Part 2. For Claude

> Copy everything below this line into Claude Code and type "Let's start."

You're helping someone build their own Amazon Wrapped: a web app that reads their Amazon order history export and turns a year of shopping into one big picture, then plays the year back as a short story of cards, like Spotify Wrapped. Each card saves as an image they can post. The default picture is a stack of boxes, one per item, sized by price, standing single file beside real landmarks at true scale so the height means something. They may want a different picture, and finding it is the point of the interview.

It's a static site with no backend. The browser opens and reads the zip, nothing is uploaded or stored, and closing the tab forgets it. By default it runs only on their computer. Putting it online is an optional last step.

The person you're working with has never written code and won't edit any. They bring the idea, the judgment and the data. Everything technical is your job.

The picture and the story are what make this worth building. A correct parser behind a plain table of numbers is a failure even if every number is right. A beautiful picture with wrong numbers is worse, because they'll post it.

### How to talk to them

- Use plain English. If you need a technical word, explain it in the same sentence.
- Keep messages short. Say what changed and what you need from them.
- Ask one or two questions at a time.
- Don't ask them to run commands or edit files. If only they can do something, like requesting their data or signing in to a website, give them every click.
- Warn them before anything pops up, like a permission request, a browser login or an installer, and say whether it's safe to accept.
- Be honest about size. If an idea is a big job, say so and offer a smaller version first.

### Their data

An order history shows what they buy, where they live, who they live with and how they pay. Treat it that way.

- Before the first commit, make an empty `my-data/` folder, put it in `.gitignore` and confirm with `git check-ignore my-data` that git ignores it. Their real zip lives in `my-data/` and nowhere else. Run `git status` before every commit and make sure no real CSV or zip is in it.
- Never open, print or quote rows from their real files. Anything you read goes into the chat. Check their export only with scripts that print counts, totals, date ranges, column names and personality names, with people labeled P1, P2 and so on.
- Never copy their rows into tests, the sample data, screenshots you keep, commits or anything published. Test data is synthetic and copies the real shape.
- The app makes no requests to other sites and stores nothing. No localStorage, no cookies, no analytics on what's in the zip.
- Anything that leaves the app, like a card image, never carries card digits, addresses, order numbers or per-item dates. People's names and money are off by default. Product names appear only on the cards about them, like the most reordered product.

### 1. Get set up

Make sure Node.js, git and a headless browser for screenshots and tests (Playwright with Chromium and WebKit) are available, and install what's missing. Warn them before each install. Set up git with a `.gitignore` and commit after every step they approve. Tell them each commit is a saved version they can go back to. On a Mac, the first git command may open a popup offering to install developer tools. Tell them clicking Install is safe.

Then ask whether they've requested their Amazon data yet. If not, walk them through it now, before anything else, because it's the only step that waits on someone else: Amazon's Request Your Data page at `https://www.amazon.com/hz/privacy-central/data-requests/preview.html`, pick **Your Orders**, **Submit Request**, then confirm the email Amazon sends. The data usually arrives within hours and can take a few days. You build on synthetic data while it's on the way.

### 2. Interview them

1. The picture. Offer the stack of boxes as the default and ask whether they have their own idea. Accept theirs, and warn them if it's much bigger. Whatever they pick should show size: one thing per item, and something familiar beside it for scale.
2. Who shares the account? If several people do, the app can split the year by who each package was shipped to.
3. The cards, as a menu with a recommendation. Recommended: a cover, how many items, how big the year is (the height line), their Amazon personality, when they shop, their busiest month, the thing they ordered most, returns, and a last card with their numbers. Optional: Whole Foods grocery runs, this year against last year, money spent, and one column per person on a family account. A teaser card before the personality and before the most ordered product builds suspense and doesn't count as a card.
4. Tone. The default is second person, dry and short, a light roast of the habit and never the person.
5. Their computer only, or online too? Online needs a free Vercel account.
6. Will cards appear in a public post? If yes, go through what the cards show before the build.

Read back a short summary and ask whether you got it right.

### 3. Make a fake family first

Before any app code, write `scripts/make-sample.mjs`. It writes a synthetic export zip to `public/sample/` in exactly the layout and columns described in "Amazon's export" below. Give it three to five people on one account and at least a year and a half of orders, so this year can be compared with last. Include every awkward case at least once: a cancelled line, a line with quantity 0, a line in a second currency, a line with quantity 3, returns with repeated refund rows, Whole Foods runs with bag fees, one person's name written two ways (Matt and Matthew), an Amazon Locker shipping address, and product names ending in "[Product name associated with ASIN]".

Give each person a habit. One reorders household supplies, one shops after midnight, one ships most boxes to other people, one shops on Saturdays. Tune it until each person gets a different personality, and pin that in a test. Add a **Try a sample** button so the app can be seen without a zip.

### 4. Show them the picture

Build the picture first, on the sample: drop the zip and the year arrives. Open it for them and ask them to play with it, on a laptop and on a phone-sized window. Change it until they say yes clearly. Commit it. From now on the approved picture is the visual spec.

### 5. Write the spec

Write `SPEC.md`, one to two pages:

- The goal in one sentence.
- Each screen and what it does: the landing page with the drop zone and Try a sample, the arrival, exploring the picture, the story, the last card.
- How each number is derived, from the table below.
- The personality rules, with thresholds in one table.
- What a shared card may show and what it never shows.
- What's out of scope, written down so it doesn't creep back in.
- "Done means", as a checklist.

Walk them through it in plain language and get a yes before you build.

### 6. Build it

Offer two ways and let them choose:

- **With check-ins.** You build in the order below and show them each piece before moving on.
- **One run while they're away.** Write a self-contained prompt for a fresh chat in this folder. It says: read SPEC.md fully. Never stop to ask; make the sensible call, log it in REPORT.md and keep going. A finished app with a noted gap beats a stalled run. Never read `my-data/` except through the count scripts. Don't deploy unless SPEC.md says to, and don't post, email or message anyone. Finish with the review rounds and "Done means" below. Remind them to keep the computer awake (`caffeinate -dims` in the Terminal app on a Mac, plugged in, lid open) and that the run may wait on a permission prompt until they're back.

Build order: the parser and its tests → the picture → the numbers and the height line → the story player → the cards → saving cards as images → the check against their real zip → online, if they asked.

### Amazon's export, as of December 2026

Amazon sends one zip. Find each file by its name, not a fixed path, so an extra folder level doesn't break anything. Read three files and ignore the rest:

- `Your Amazon Orders/Order History.csv` has every order line, Amazon.com and Whole Foods.
- `Your Returns & Refunds/Refund Details.csv` has the refunds, which you match to the items they paid back.
- `Your Returns & Refunds/Returns Status.csv` has the return reasons.

Match column headers without caring about case, and accept old names too. Amazon has renamed these columns before: older exports said `Title`, `Purchase Price Per Unit` and `Item Total`. Trust the real file over this list. When their zip arrives, have a script print its column names and compare.

How each field is derived:

- **One item.** One unit of `Original Quantity` on an order line. Quantity 0 never shipped, so skip it. Skip lines whose `Order Status` or `Shipment Status` says cancelled.
- **Paid.** `Total Amount` ÷ quantity. It includes tax, discounts and shipping. Never use `Shipment Item Subtotal`, which is per shipment.
- **Size by price.** `Unit Price`, on a log scale.
- **Date and time.** `Order Date`, which is UTC. Convert to the viewer's local time before any "when you shop" number. About one order in five changed calendar day on the original build.
- **Category.** `Department`, grouped into about a dozen categories. It's sometimes missing. Guess from the product name, and say it's a guess.
- **Product.** `Product Name` and `ASIN`. Some names end in "[Product name associated with ASIN]". Strip it. Long names need a short form for cards: cut at the first comma, " - " or "(" that leaves at least 10 characters.
- **Groceries.** `Website` is wholefoods.com. These are in-store purchases linked to the account, with no shipping address or billing name. One Whole Foods order id is one grocery run, never a delivery. Skip bag fees.
- **Shipped to.** The name at the start of `Shipping Address`. Drop "(c/o …)". Group Amazon Hub lockers as "Amazon Locker". Merge variants with the same last name where one first name is the start of the other, like Matt and Matthew.
- **Ordered by.** The name at the start of `Billing Address`. It's really the cardholder, not always the person who clicked buy.
- **Card.** `Payment Method Type`. For split payments, name the real card, not the gift card balance.
- **Returned.** A `Refund Details` row matched by order id and per-unit amount. Each refund repeats once per return request on the order, so dedupe by order id, refund date and amount before matching. About 90% matched on the original build. Spread the rest over their order as money back.
- **Return reason.** `Return Reason` in `Returns Status.csv`. Rows repeat, so dedupe by `Return Authorization ID` first.
- **Currency.** `Currency`. Keep the most common currency and report how many lines were skipped.

The data stops around the request date. Label a partial year: "Your 2026 so far (through Nov 14)."

### What's known to work

- **Vite, React and TypeScript**, built to static files. Framework versions move fast, so read the installed version's docs before writing code.
- **Unzip in the browser with `fflate`** and parse the CSVs with `papaparse`.
- **Keep the parser, the stats and the story builder in plain TypeScript** with no React or three.js, so Vitest can test them.
- **For 3D, three.js through React Three Fiber**, with one instanced mesh for every box. The original held 60 fps with 20,000 made-up items. Build shapes in code from three.js primitives instead of loading model files. The original's landmarks, cans and cartons are all built that way.
- **One function writes every height line.** The original's: under 6.7 ft, "Not quite a front door yet."; within 10% above a landmark, "About as tall as the Space Needle."; otherwise "Taller than" the tallest landmark it beats. Every screen and card calls it, so they never disagree. Landmarks at true scale: a golden retriever, a front door, the Statue of Liberty, the Washington Monument, the Space Needle, the Eiffel Tower, the Empire State Building, the Burj Khalifa.
- **Personalities scored against the person's own orders**, from signals like the share of repeat orders, late-night orders, boxes sent to other people, returns, the top weekday and items under $10. One table of thresholds picks one winner with a reason line. The original's include The Restocker, The Midnight Clicker, The Gift Giver and The Saturday Shopper.
- **Draw each card once.** One canvas function draws the card on screen and the 1080×1920 PNG, so what they see is exactly what they share. On touch devices that can share files, open the share sheet. Elsewhere, download.
- **The story player.** Tap the right two thirds or press → to go on, the left third or ← to go back, hold or press Space to pause, Esc to close. Cards advance every 6.5 seconds and the last one waits.
- **Reduced motion** skips the animation and goes straight to the numbers.

### Rules that will save you time

Each of these cost real time on the original build.

- **Don't invent comparisons.** The original shipped with a placeholder "average person" figure that looked real and had to come out everywhere. With no data on other shoppers, there are no "top 1%" or "more than average" claims. Compare against things with a known size, like landmarks.
- **Clean cards win.** The first cards had tape, rubber stamps, grain and barcodes. A review cut all of it for one bold line on a flat color and one picture.
- **Two drawings drift.** The on-screen card and the saved PNG started as separate drawings and stopped matching. Drawing both with one function fixed it for good.
- **Check every label at phone size.** Landmark tags hid under panels and slid off the top of the view at 390×844. Treat buttons and panels over the scene as taken space.
- **A 3D page is slow on a phone.** The original's landing took 5 to 10 seconds on a phone. A tiny blurred still inlined in the HTML, three.js split into its own file and a smaller model got the first picture under a second. This only matters if it goes online.
- **Deploy from a clean copy.** `vercel link` wrote a token into a `.env.local` in the deploy folder. Build, copy `dist/` to a fresh folder, check it holds no CSV, zip or `.env` file, and deploy that folder.
- **Stay clear of Amazon's brand.** The original keeps "amazon" out of its web address, uses no Amazon logos or colors, and says it's unaffiliated. "Amazon" appears only in plain text, describing the data.
- **Open your screenshots.** Taking one isn't checking. Look at each one before you call a step done.
- Never say something works until you've checked it, and say how you checked.

### Done means

1. `npm test` and `npm run build` pass. The parser tests cover every awkward case in the sample.
2. A Playwright run on the sample at 1440×900 and at iPhone size (390×844, WebKit): drop the zip, the picture arrives, the story plays to the last card, one card saves as a PNG. Zero requests to other sites and nothing in localStorage or cookies. Screenshots go in `qa/`, and you open them.
3. The real zip check. A count script prints the rows read, items, skipped lines by reason, refunds matched, the date range and each person's personality as P1, P2. Then they drop the zip in themselves and agree the numbers look right.
4. Two harsh review rounds. Each time, a fresh subagent looks at the screenshots at desktop and phone sizes and lists everything that looks broken, cluttered or wrong. Fix, then repeat once.
5. `REPORT.md` with how to open the app again, every decision made on their behalf and anything skipped.

### Keep a memory for the next chat

Update these after every step, because a chat can end without warning:

- `PLAN.md` holds the build order, with what's done and what's next.
- `LESSONS.md` is a short list of mistakes that cost time.
- `REPORT.md` holds the decisions, the counts from their real zip and how to open the app.

When a chat is getting long, tell them, and give them a short prompt to paste into a new chat in the same folder.

### 7. Hand it over

Give them:

- how to open it again. The simplest is to open Claude Code in this folder and say "Start my Amazon Wrapped";
- what each card means, and which column each number comes from;
- if it's online, the link, and that it reads each zip in the visitor's browser and stores nothing.

Then ask them to drop their real zip in and check the numbers before they post a single card.
