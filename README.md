# Shakked Brand

I build tools for AI agents and web apps that have to work outside a demo. Here are three projects and the problems that made me build them.

## AutoEdit · An engineering harness for autonomous video editing

Anyone can ask Claude to edit a video. Before I built AutoEdit, that could take hours and burn through an entire Claude session. **With AutoEdit, I got the first revision down to roughly 30 minutes on Claude Pro, using about 20% of the session’s usage allowance. Later revisions could take as little as 5 minutes.** All local video processing ran on hardware roughly nine years old.

AutoEdit produces contact sheets and measures camera shake, soft focus, and noise. The agent turns its choices into a frame-level plan. The harness checks where cuts fall against the music and renders a review, reusing cached shots when it can. On the third version of one travel edit, the run report recorded **112 cached renders reused**. I've sold videos produced with the tool.

**[Watch the 44-second walkthrough from a real edit](https://www.linkedin.com/feed/update/urn:li:activity:7534392755112800256/)**

## Secta · Group coordination without a central account

I wanted a group to be able to plan a trip, vote on decisions, and split expenses without making a hosted account the thing that owns the group.

In Secta, your device creates your identity, and group data is kept on members' devices. You can pair a second device with a QR code or recover from an encrypted backup. The interesting problem is what happens when people work offline: devices need to reconcile changes when they reconnect without treating one server as the owner of the group's history.

**Share files without sacrificing quality.** Files go directly between devices when possible, without recompression. Secta strips metadata from shared media for privacy. Groups can configure a TURN relay for networks where devices can’t connect directly.

**See what matters to you.** Highlights surfaces the group updates relevant to you, so you don’t have to sift through the whole conversation.

**The roadmap: make groups work better first.** I built Secta’s protocol from scratch around a focused goal: give groups something a WhatsApp-style chat thread doesn’t, a way to keep plans, decisions, and shared expenses organized as the group grows. The longer-term goal is to build more features and services on top of that same free infrastructure, shared by the people who use it.

The 19-second walkthrough follows a test group from setup to saving a hike plan, then reloads the app to check that the plan is still there.

**[Download the Secta walkthrough (MP4)](https://raw.githubusercontent.com/catsmonster/catsmonster/main/media/secta-demo.mp4)**

[![Secta’s Upcoming view showing the saved Sunrise hike test plan](media/secta-saved-plan.jpg)](https://github.com/catsmonster/catsmonster/blob/main/media/secta-demo.mp4)

## Galvando · A marketplace tested with real sales

I built Galvando, then used it to sell real items to real buyers. Their feedback showed me where the buying and selling experience could be clearer, and I used it to improve the app. I built and tested both sides of the marketplace, from listings and offers to messaging and appointment scheduling.

I built it with an earlier generation of AI coding agents. Getting useful work out of them meant reviewing their changes closely, testing the buyer and seller flows myself, and stepping in to redirect them when they went off track.

**[Browse the live marketplace](https://galvando.com/browse)** · No sign-in needed to browse.

## Public code

- [Restaurant-app](https://github.com/catsmonster/Restaurant-app) · A React restaurant management app I originally built in 2019, with table and order workflows.
- [claude-quota-guard](https://github.com/catsmonster/claude-quota-guard) · A Claude Code plugin for pausing near usage limits and resuming after reset.

*AutoEdit, Secta, and Galvando are portfolio showcases. Their source code is not included here.*

[LinkedIn](https://www.linkedin.com/in/shakked-brand/)
