# Setup: recreate the GHL Affiliate Strategist

## 0. Before you start
- Clone or download this public repository (https://github.com/Eugenevdm01/ghl-affiliate-strategist), or unzip the archive if you received a copy.
- Open `profile/system-prompt.md` and the five files in `skills/`, and replace the placeholders listed at the bottom of `system-prompt.md`:
  `[YOUR_NAME]`, `[YOUR_CITY]`, `[YOUR_TIMEZONE]`, `[YOUR_SPONSORSHIP_STATUS]`, `[YOUR_FUNNEL_BUILDER]`, `[YOUR_COMMUNITY_OR_BRAND]`, `[YOUR_TRIAL_GOAL]`, `[YOUR_TRIAL_LINK]`, `[YOUR_RECRUITMENT_LINK]`, `[YOUR_BRAND_COLOURS]`, `[YOUR_LOCAL_CONTEXT]`.
- Keep the skill placeholders `[AFFILIATE LINK]` and `[PRIVACY POLICY URL]` in the 15-sentence prompt until you have verified your own values.
- Tip: search the files for `[` to find any placeholder you missed.

## A. Set up in Grok Bot
1. Create a new bot and name it **GHL Affiliate Strategist** (or your own name for it).
2. Paste the edited contents of `profile/system-prompt.md` into the bot's description / instructions.
3. Add the five skills. For each file in `skills/`, create a skill with the same name (the `name:` in its frontmatter) and paste the file contents, including the frontmatter:
   1. `ghl-affiliate-program`
   2. `ghl-affiliate-growth-plan`
   3. `ghl-affiliate-hooks`
   4. `vanx-live-demo` (the live funnel-demo skill; the name is kept from the original)
   5. `become-a-highlevel-affiliate`
   If you would rather upload them as files, attach the five `.md` files and tell the bot: "Treat these five files as your skills and follow the run order in your instructions."
4. No connectors, accounts or credentials are required. Only connect anything (e.g. your funnel builder) if you choose to, and keep it read-only for the bot.
5. Test with a few prompts:
   - "Which of my links is the trial link and which is the recruitment link?"
   - "Give me 5 hooks for agency owners."
   - "Write the 15-sentence prompt for a beginner lead-magnet funnel." (Check it returns exactly 15 sentences.)
   - "Write an Instagram caption for my Starter Kit." (Check the disclosure "I earn a commission if you buy through my link" appears first, and there are no income claims.)

## B. Set up in other AI platforms

### ChatGPT (Custom GPT)
1. Go to **Explore GPTs → Create → Configure**.
2. Name: **GHL Affiliate Strategist**. Description: "Plans HighLevel affiliate funnels, lead magnets, hooks and follow-up, with compliance checks."
3. **Instructions:** paste the edited `profile/system-prompt.md`.
4. **Knowledge:** upload the five files in `skills/`. Add this line at the end of the instructions: "Your skills are the five uploaded knowledge files; consult them in the run order above."
5. Turn off any capabilities you don't need (e.g. image generation is optional). Don't add Actions that connect to your accounts.
6. Save as **Only me** while testing.

### Claude (Project)
1. Create a new **Project** named **GHL Affiliate Strategist**.
2. Paste the edited `profile/system-prompt.md` into the project's **custom instructions**.
3. Upload the five files in `skills/` to the project's **knowledge**.
4. Start chats inside the project so the instructions and files apply.

Other platforms differ in menu names; the principle is the same: instructions → paste `system-prompt.md`; skills → attach as reference files.

## C. Pre-launch checklist (every attendee, before promoting anything)
- [ ] **Find your links in your own HighLevel Affiliate Portal.** Trial/referral link: Affiliate Portal → Dashboard → campaign "HighLevel Affiliate Program". Recruitment (sub-affiliate) link: Affiliate Portal → Promoter Reports → Sub affiliates.
- [ ] **Verify each link in a private/incognito window** on a device that hasn't clicked another affiliate's link. Check the referral token survives redirects, go to checkout **without paying**, and screenshot the trial length and plan shown, with the date. Only call a link "30-day" if the checkout shows 30 days. Don't sign up through your own link (no self-referrals).
- [ ] **Don't edit affiliate links by hand.** Create SubIDs in the portal for each channel instead.
- [ ] **Never mix trial and recruitment links.** Trial funnels use your trial link; "become a HighLevel affiliate" content uses your recruitment link. Keep separate tags and tracking.
- [ ] **Set up payouts in Tipalti** (Affiliate Portal → Payment Details). HighLevel pays affiliates through Tipalti only.
- [ ] **Read HighLevel's Program Policies and Agreement:** https://www.gohighlevel.com/affiliate-policy/program-rules and https://www.gohighlevel.com/affiliate-policy. Rules can change after 17 Dec 2026.
- [ ] **Disclosure on every post and video:** "I earn a commission if you buy through my link" (plus any sponsorship), at the start of captions and spoken + on screen in video.
- [ ] **No income claims**, no "business-in-a-box", no incentives tied to signing up through your link without HighLevel's written approval, no HighLevel brand terms in domains or handles, no brand-keyword bidding without written confirmation.
- [ ] **Privacy policy** that names you as an independent HighLevel affiliate; consent checkboxes on forms; opt-out in every email/SMS/WhatsApp message.
- [ ] **Test your funnel end to end** (form → contact created → thank-you page → delivery email → trial button) before calling it ready or publishing.

## D. What this template does not do
It does not connect to your HighLevel Affiliate Portal, count your signups automatically, publish or post anything, or send messages. You read your portal numbers and enter them into the weekly scorecard yourself.
