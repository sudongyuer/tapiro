# Onboarding research: award winners and measured results (2026-11-23)

Asked by the owner after three onboarding prototypes were rejected: research award-winning onboarding worldwide,
then propose directions before drawing anything. Earlier, narrower research lives on the design canvas
(07 调研参考 → 「首次体验调研 · 15 个 App」).

## What the awards say

Design awards rarely judge onboarding on its own. Where an Apple Design Award citation names it, the app is almost
always a game, and the praise is the same: you play before you are told.

| App | Award (primary source) | What the onboarding does |
|---|---|---|
| Railbound | ADA 2023 Interaction, winner ([newsroom](https://www.apple.com/newsroom/2023/06/apple-announces-winners-of-the-2023-apple-design-awards/), [Behind the Design](https://developer.apple.com/news/?id=0x08hncy)) | No words; level 1 is impossible to fail; each control is taught only when first needed; easy undo. |
| Rytmos | ADA 2024 Interaction, winner ([ADA 2024](https://developer.apple.com/design/awards/2024/)) | One gesture, one obvious end state; complexity added later. |
| Afterplace | ADA 2023 Delight and Fun, winner ([ADA 2023](https://developer.apple.com/design/awards/2023/)) | No intro cutscene; the world is the tutorial. |
| Moonlitt | ADA 2026 Interaction, winner ([newsroom](https://www.apple.com/newsroom/2026/06/apple-reveals-winners-of-the-2026-apple-design-awards/)) | The only non-game citation naming "easy onboarding"; flow undocumented. |
| Pine Hearts, stitch. | ADA 2026 / 2023 Inclusivity ([ADA](https://developer.apple.com/design/awards/)) | Comfort options (text, motion, sensory) before play. |
| Skate City: New York | ADA 2025 Interaction, finalist ([ADA 2025](https://developer.apple.com/design/awards/2025/)) | Lessons spaced across sessions. |
| Duolingo | ADA 2023 Delight and Fun (characters, not onboarding) | Duo greets, two questions, a real exercise before any account, sign-up offered as "save your progress". |
| Flighty | ADA 2023 Interaction | First screen filled with the user's own imported flights, never empty. |
| Bears Gratitude | ADA 2024 Delight and Fun | Onboarding sets up one thing: the daily reminder. |
| ReciMe | RevenueCat Shippies 2025, best onboarding ([RevenueCat](https://www.revenuecat.com/blog/company/shippies-2025-winners)) | The user imports a real recipe of their own inside onboarding; value within 60 s. |
| The Pump | Shippies 2024, best onboarding ([RevenueCat](https://www.revenuecat.com/blog/growth/shippies-winners-2024)) | Opens with a mock FaceTime call from a character before any form. |
| Plaid Layer | Webby 2026 Fintech ([Webby](https://winners.webbyawards.com/2026/apps-software-immersive/consumer-apps/fintech-financial-services-banking/386002/plaid-layer-the-internets-fastest-financial-onboarding-experience)) | About 15 s sign-up by pre-filling what the device knows. |

Unverified and not used: "award-winning onboarding" claims for Finch and Lemonade; Finch's Editors' Choice.

## Measured results

| App | Change | Result | Source |
|---|---|---|---|
| Duolingo | A lesson before sign-up | about +20% DAU | [First Round](https://review.firstround.com/the-tenets-of-a-b-testing-from-duolingos-master-growth-hacker) |
| Duolingo | Skippable prompts first, a required wall after several lessons | +8.2% DAU; a required wall alone did "significantly worse" | same |
| Monzo US | Screens 39 → 17, autofill, risk-based ID check | completion 9% → 40% | [Monzo](https://monzo.com/blog/how-we-cut-time-to-sign-up-for-monzo-us-from-17-minutes-to-4-minutes) |
| Calm | Reminder prompt right after the first session | 40% set one (under 1% from Settings) | [Amplitude](https://www.amplitude.com/case-studies/calm) |
| Headspace | A "why are you here" quiz | course starts 31% → 63%, but no rise in meditation days | [Irrational Labs](https://irrationallabs.com/case-studies/headspace-doubled-course-starts/) |
| Superhuman | Guided full-screen setup with defaults | completion 30% → 98%; an optional checklist changed nothing | [First Round](https://review.firstround.com/superhuman-onboarding-playbook/) |
| Monzo | Explaining why at the ID video step (plus a camera rebuild) | drop-off 25% → about 5% | [Android stories](https://developer.android.com/stories/apps/monzo-camerax) |

Not to do: tip-card carousels ([NN/g](https://www.nngroup.com/articles/mobile-app-onboarding/)), optional checklists,
a hard sign-up wall at launch, permission prompts before value, judging onboarding by taps instead of the habit.

## Local, two-sided and mascot-led apps

- Nextdoor asks for place before identity; a first member founds a new neighbourhood.
- BlaBlaCar shows trust signals on every person card; 88% of surveyed members highly trust full profiles
  ([newsroom](https://newsroom.blablacar.com/inside-story/in-trust-we-trust)).
- Too Good To Go lets the user set a location by hand when permission is declined.
- Partiful's invite link works without the app and pulls guests in.
- Pokémon GO, Finch and Duolingo make the first value single-player, so an empty network never shows first.
- Uber asks for one identifier with no sign-in / sign-up fork ([Uber](https://www.uber.com/gb/en/blog/mobile-onboarding/)).
- Olio says plainly that listings depend on neighbours and offers to widen the radius or post a "Wanted".

## Patterns that hold across all three sets

1. The first screen is a real action with the user's own content, not a story about the product.
2. The first action cannot fail and is easy to undo.
3. Each control is taught when it is first needed.
4. The account is asked after the first success, softly first ("save this"), required only later.
5. One or two questions at most, and their answers visibly change the next screen.
6. A habit hook (notifications) is asked right after the first success, once.
7. Characters greet and frame; they do not narrate a slideshow.

## What this says about drafts 1–3

All three drafts were scripted stories: a fake request, a fake helper, a fake delivery, a fake sticker. The research
points the other way: the award winners and the measured wins put the user's real first action on screen.
