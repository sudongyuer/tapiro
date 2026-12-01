# Tapiro

- Tapiro is a nearby mutual-help app: bounties, shared rides and 问小貘. iOS only; never Android.
- Copy, AI prompts, the website and store listings never position Tapiro around one country or around students;
  country-specific behaviour (MYR, DuitNow, Malaysian phone numbers, the BNM rate) stays where it is functional.
  Reason: the owner said twice that this narrows the audience (2026-11-21).
- Stack: Expo SDK 58 (React Native 0.88), TypeScript, Expo Router, bun. Install packages with
  `bunx expo install`, not `bun add`.
  Read the versioned Expo docs (`https://docs.expo.dev/versions/v58.0.0/`, index at
  `https://docs.expo.dev/llms.txt`) before writing code; do not rely on memory.
- Backend: Supabase, region `ap-southeast-1` (Singapore). Reason: PostGIS nearest-neighbour
  queries, relational data with RLS, native ID-token auth (docs/research/2026-10-04-feasibility.md).

## Working with the owner

Reason: these preferences lived only in one machine's agent memory; work must resume from the repo alone (user,
2026-11-03).

- Reply to the owner in Chinese, including progress notes and reports; code, paths and identifiers stay as they are.
- The owner handed over what Tapiro is for and how it is built (2026-11-17): decide product direction, scope, UI,
  copy and architecture yourself, record each choice with its reason in the spec or plan's decisions table, and list
  them in reports for veto. Still ask before the items in the merge rule below (paid services, accounts or
  certificates, deletes, the hosted Supabase project) and before publishing anything outside the repo.
  Reason: the owner said the codebase is ours to decide (2026-11-17), after 40+ questions were answered 「都按推荐」.
- Before telling the owner something waits on them, run `node scripts/owner-blockers.mjs` and quote its lines. Reason:
  Model Studio, APNs and the Paid Apps agreement were reported as pending days after they were done (2026-11-25).
- A question goes at the end of the turn's final message with its context and numbered options; afterwards name it
  by number only (「第 N 题待定」) until the summary for the owner's return.
- An open choice the owner would see or feel is drawn as Tapiro screens on the design canvas
  (https://claude.ai/artifact/34EC3qaCsv1ibJZ4oeGK3o) before it is asked; canvas media is uploaded as assets
  (`/_blob/<id>`), since file paths render black. Style samples are drawn as stand-ins next to a polished,
  model-agnostic prompt; do not block on API keys.
- Before building an answered choice, read its drawing on the canvas, not only the plan's one-line answer. Reason:
  120 A's line said "dim while sending"; the board the owner answered drew a spinner and no dimming (2026-11-06).
- A new feature area starts with reference research and a direction agreed with the owner, then one screen at a
  time. Reason: the first carpool round, drawn without research, was rejected whole (2026-10-31).
- Push and open PRs on your own branches, and squash-merge your own PRs without asking, only through
  `scripts/merge-when-green.sh <pr>`, never `gh pr merge` directly. Reason: `checks --watch; merge` and a watch that
  returned before any check registered merged two PRs before CI finished (2026-11-17). Ask before paid services,
  accounts or certificates, deletes and the hosted Supabase project. Force pushes are blocked by a PreToolUse hook
  (`scripts/block-force-push.ts`); ask the owner instead. Reason: subagents force-pushed their own branches twice in
  two days without asking (2026-11-21).
- Website changes (`website/`) deploy after merge with `cd website && bunx wrangler deploy` from the updated main
  checkout and are checked live afterwards. Reason: the owner allowed it (2026-11-17).
- One review round per step; fix every finding at once and re-review only after an Important or Critical finding.
- When the owner is away, continue into the next step with the ★ options and list them for veto in the return
  summary.
- One main session; new work runs as subagents in their own worktrees. Implementation screenshots go in the PR, not
  on the canvas.
- Answer feedback with its implications, gaps and a recommendation, not only the literal change.
- On a physical iPhone, sign in and set up the app yourself with agent-device; ask the owner only when the phone
  blocks automation (the UI Automation passcode prompt, a locked phone) or for the destructive steps below. Reason: the
  owner asked not to be called for device sign-in (2026-11-21); the rule lived only in one machine's agent memory.

## Boundaries

- iOS only. Do not add Android implementations, fallback stubs, or Android build scripts.
- Deployment target iOS 26.0 (latest two majors). SDK 58's template uses UIScene
  (`SceneDelegate.swift`); do not opt out. Reason: apps built with the iOS 27 SDK must use the UIScene lifecycle.
- All first-party native code and native UI live in `modules/tapiro-kit`, registered through
  one module facade; no separate bridge packages. Import native APIs only through its typed
  facade; remove event subscriptions on unmount; UIKit work runs on the main queue.
- Exception: the Live Activity widget extension is a separate target generated by a config
  plugin; its shared code stays in the kit. Reason: ActivityKit UI must run in an app extension
  (docs/specs/2026-10-11-foundation-design.md).
- When RN cannot meet a UI requirement at system quality, implement it in Swift in the kit
  instead of approximating it in RN. Never imitate a control the platform provides, and never
  simulate a native effect (glass, blur, scroll edges) with decorative RN overlays.
- `ios/` is generated by prebuild and never edited by hand; persist changes in app config,
  config plugins, or the kit.
- Dev builds only (`expo run:ios` / EAS). Expo Go cannot run Rive, Google Sign-In, or the kit.
- Never disable code signing (`CODE_SIGNING_ALLOWED=NO`), including Simulator builds.
- Credentials live in Keychain (Supabase session via secure storage). Never commit tokens,
  `.env` files, or private service configuration.
- Auth uses native ID tokens (`expo-apple-authentication`, Google Sign-In) with
  `signInWithIdToken`; no web OAuth. Reason: avoids Apple client-secret rotation.
  Exception: a `__DEV__` build whose Supabase URL is a loopback host may sign in with email and password as the
  seeded test accounts (`bun run db:test-accounts`); release builds and verify mode never show them. Reason: the owner
  plays two-phone flows without a paid Apple account (owner, 2026-11-04).
- Before destructive operations (revert, reset, delete), inspect the working tree
  and ask for confirmation.

## UI baseline

- Apple HIG is the primary UI requirement. `docs/design-language.md` lists the only places
  Tapiro adds its own expression (stickers, mascot, one accent).
- Preserve native navigation, safe areas, VoiceOver labels on every interactive element, and
  touch targets of at least 44 pt.
- Tabs use Expo Router NativeTabs (`expo-router/native-tabs`); each tab owns a native
  Stack. Drill-down uses push with system back and interactive pop; sheets are for transient
  flows only.
- Stack headers are transparent and use `scrollEdgeEffects`; do not combine them with
  `headerBlurEffect`. Reason: react-native-screens warns the two effects overlap on iOS 26.
- Dynamic Type: acceptance runs at the default (Large) size. Text keeps the system scaling
  behaviour, but do not add separate layouts or remount logic for accessibility sizes.
- A row that pushes a screen stays selected until the return transition deselects it. Views that
  own keyboard layout natively are not wrapped in RN keyboard avoidance. Source: expo-ios-starter.

## Platform pitfalls

- In a `formSheet` route, a `ScrollView` is the screen's first child (floating views go after it as siblings). Reason:
  wrapped in a `View`, the sticker calendar's ScrollView drew nothing and never scrolled, while its siblings showed
  (2026-11-21).

- After adding or removing files under `modules/tapiro-kit/ios`, run `pod install` in `ios/`.
  Reason: CocoaPods snapshots the podspec source glob at install time; new files are not
  compiled until then.
- expo-notifications reports provisional authorization as `undetermined`; check
  `ios.status === PROVISIONAL`. Reason: observed in the feasibility prototype.
- Custom push data goes under the payload's `body` key. Reason: expo-notifications reads
  `content.data` from `userInfo.body`; top-level keys arrive as `data=null`.
- A status bar style for a tab's screen goes on the root screen holding NativeTabs (`statusBarStyle` through
  `setOptions`). Reason: options on screens under the tabs never reach UIKit, and `expo-status-bar`'s component does
  nothing with view-controller-based appearance (the home clock stayed white over the stage; 2026-11-07).
- A scratch Supabase workdir gets a new path each time (`mktemp -d`); never recreate one at the same path. Reason:
  Docker Desktop keeps the deleted bind source cached, and `functions serve` fails with 「destination … must be a
  directory」 until something binds that path again (2026-11-13).
- A migration that adds a public table, sequence or function grants each Data API role (`anon`, `authenticated`,
  `service_role`) what it uses; stack-test fixtures write through `scripts/local-db.ts`, not the service role. Reason: hosted projects grant nothing by
  default and `fx-rate` failed only there (2026-11-21); local stacks now match (`api.auto_expose_new_tables = false`).
- The expo-location plugin adds Always and motion usage strings by default; set them to
  `false` unless a spec requires them. Reason: unused permission strings draw review questions.

## Localization

- Languages: `zh-Hans` (fallback), `en`, `ms`. Resolution: stored in-app choice > system
  locale matched on language + script > `zh-Hans`. Use `expo-localization` plus one i18n library.
- App config declares `supportedLocales`, `CFBundleAllowMixedLocalizations: true`, a `locales`
  map for the app name and permission strings, and `supportsRTL: false`.
- No user-facing string is hard-coded; every string exists in all three locales.
- Usage order is `zh-Hans` > `en` > `ms`; prioritise copy, review and checks in that order. `ms` is
  checked mainly because it has the longest copy. Source: user, 2026-10-26.

## Animation

- Build UI motion with the `animate-expo` skill: decide whether it should animate first, then offer
  numbered options before writing it. Source: expo-ios-starter.
- Mascot animation uses Rive (`@rive-app/react-native`, pinned exact version; it is 0.x and
  churns). Load each `.riv` once and share it; commit the generated `*.riv.d.ts`; `riv` is in
  Metro `assetExts`.
- UI motion uses Reanimated, animating transforms and opacity only. Never drive SVG
  attributes via `useAnimatedProps` in lists. Reason: ~3x CPU in the prototype.
- Ambient motion runs finite cycles, then rests; no `withRepeat` with -1/Infinity and no
  `animationIterationCount: 'infinite'` (ESLint `no-restricted-syntax`; spinners may disable it with a
  reason). Reason: the welcome loops saturated the Simulator render server (2026-10-15).
- Performance sign-off happens on a device with Instruments, never on Simulator numbers.

## Layout

- `src/app/`: Expo Router routes only; screens compose features.
- `src/features/<feature>/`: one folder per feature; features do not import each other.
- `src/lib/`: Supabase client, i18n, shared utilities. `src/ui/`: design-system components.
- `modules/tapiro-kit/`: the Swift kit. `supabase/`: migrations and Edge Functions.
- `src/debug/`: development-only Debug scenes (fixtures + production components); reachable only
  when `__DEV__` or verify mode. `verification/ui/`: offline UI checks (see its README).

## AI

- Every cloud AI call goes through a Supabase Edge Function pinned to Singapore; no model or
  provider key ships in the app. Reason: keys in a client are extractable.
- Primary model: Qwen on Alibaba Model Studio international (Singapore), per-workspace
  endpoint, pinned model IDs. Fallback: DeepSeek models through the same Model Studio account;
  never the DeepSeek direct API. Reason: data stays outside the PRC and is not used for
  training; direct DeepSeek stores data in the PRC (docs/research/2026-10-04-ai-providers.md).
- Apple on-device Foundation Models is optional, always gated on
  `SystemLanguageModel.default.availability`; Malay always uses the cloud path. Reason: no
  Malay support; unavailable on mainland-China iPhones and pre-iPhone 15 Pro devices.
- The AI never performs an action: tool calls produce drafts, and nothing is published,
  accepted, cancelled or sent to another user without the user's tap.
- Before the first cloud AI call, show a consent screen naming the provider and purpose, and
  record the consent. Reason: App Review 5.1.2(i) and PDPA cross-border transfer.
- A per-user daily limit on AI usage is enforced in the Edge Function.
- Speech-to-text tries SpeechTranscriber → DictationTranscriber → SFSpeechRecognizer on device,
  then cloud Qwen ASR; map en-MY to en-US. Speech is verified on a physical device only.
  Reason: none of the engines produced output on the iOS 26.5 Simulator.
- Native AI and speech live in `modules/tapiro-kit`: map native errors to typed result codes
  in Swift, stream through events tagged with a `requestId`. Reason: thrown Swift errors reach
  JS as untyped `UnexpectedException`.
- Every AI flow has a manual path that works without AI.

## Docs and specs

- Specs: `docs/specs/YYYY-MM-DD-<topic>-design.md`, indexed in `docs/specs/README.md`.
  Plans: `docs/plans/YYYY-MM-DD-<topic>.md`. These locations override any tool default
  (for example superpowers' `docs/superpowers/specs`).
- New specs start from `docs/specs/_template.md` with `status: proposed`. Only the human
  moves a spec to `approved`.
- After a feature is implemented and before its PR is opened or updated, run the
  `spec-lifecycle` skill to append the Implementation Record, set `status: implemented`,
  and update the index. `node scripts/check-specs.mjs --dir docs/specs` must pass.
- An overturned design gets a new spec that supersedes the old one; never delete a spec.
- `docs/status.md` says what is built, in progress, queued and waiting on the owner. A PR that changes any of
  these updates it. Reason: work must resume from the repo alone on another machine (user, 2026-11-02).

## Data integrity

Reason: payment and settlement are two-sided confirmations; a lost draft, a replayed write or a
failure shown as "empty" misleads both users (the payee list showed a failed load as "no methods",
2026-10-15). Source: expo-ios-starter.

- Persist the user's input before sending it, and keep drafts across failures.
- An acknowledgement means delivered, not completed; show progress until the outcome is known.
- Never replay a write automatically after a failure or restart; the user retries.
- Never show partial, stale or failed data as live, complete or empty.

## Checks

- Before commit: `bun run lint:changed <base>`, `bunx tsc --noEmit`, `bun run format:check` (the same
  command CI runs; run it after any scripted edit to JSON or config).
- The size check (`check:size`, run by `lint:changed` and CI) fails source files over 500 lines and `.tsx`
  components under `src/` over 300; `scripts/file-size-allowlist.json` holds today's oversized files, which may shrink
  but not grow. Reason: run on its own, it was skipped locally twice and caught by CI (2026-11-19).
- Logic tests run with `bun test`. UI work runs `node scripts/design-check.mjs`; tokens live only in
  `docs/design-language.md` and `src/ui/theme/tokens.ts`, and product code never uses raw colours,
  font sizes or font families.
- Tests when behavior changes; a production bundle when the build can change. Prefer
  behavioural checks over implementation snapshots.
- Tests assert behaviour, not snapshots or mock call counts, and each assertion must be able to
  fail: a check that passes before the screen settles proves nothing. Source: expo-ios-starter;
  two vacuous UI checks were found in review (2026-10-14, 2026-10-15).
- A change that overturns a behaviour searches `verification/ui` for the old behaviour's identifiers and copy keys
  and updates those cases in the same PR. Reason: four cases still asserted designs the audit batches had replaced and
  failed only at the milestone (2026-11-21, second occurrence).
- UI changes add or update a check under `verification/ui` (`bun run verify:build`,
  `bun run verify:ui`), run as Pace describes; screenshots for state, video for motion.
  Missing scenes, missing identifiers and timeouts fail; open the screenshots before reporting.
- UI checks run in `zh-Hans`; milestone runs (`--locales`) add `en` for every case. Cases assert app
  copy through `ui.t('<key>')`, never a literal. A case that shows long copy also declares `LOCALES`
  with `ms` to catch truncation. Milestone runs cover light and dark (Pace). Reason: no case ran in
  `en`, the second most used language, until 2026-10-26.
- Verify builds share one DerivedData per checkout (`.verify/DerivedData`). Never pass a
  per-task `-derivedDataPath`, copy the checkout to a temp directory, or call `simctl create`
  directly; the runner owns the `Tapiro Verify` Simulators (three, one when under 15 GB free).
  Reason: the disk incident below.
- Parallel agents take the Simulator only through `scripts/sim-lock.sh run <name> -- <cmd>` (FIFO tickets, dead or
  over-age holders taken over; `status` shows the queue). Reason: ad-hoc `mkdir` locks polled at different rates let
  5 s pollers starve 10 min pollers, PRs waited 15–17 h, and dead agents' locks were cleared by hand (2026-11-18).
- Verify mode (`EXPO_PUBLIC_UI_VERIFY=1`) replaces services at their boundary only; it never ships
  enabled.
- Requirements and acceptance criteria live in `docs/story-map.md`; each criterion names its test
  (`ui:`, `unit:`, `int:`, `db:`), `device` (the device checklist) or `gap: <reason>`. A behaviour change
  updates its criterion in the same task, and `node scripts/check-story-map.mjs` (CI) must pass.
  Reason: suite completeness rested on judgment; the main Alipay/WeChat path shipped untested until the
  walkthrough (KICKOFF 2026-10-15).
- Remaining work is read from `node scripts/check-story-map.mjs --open`, never listed from memory. Reason: the owner
  had to point out unbuilt features twice (2026-11-24).
- An Edge Function path that matters (signature checks, crypto, `npm:` libraries) has a stack test that calls it
  through `supabase functions serve`; Deno-only tests do not count. Reason: the Edge Runtime lacks APIs plain Deno has;
  twice the IAP signed path passed in Deno and was never run in the runtime (2026-11-11).
- Report skipped checks and why.

## Pace

Reason: in foundation step 2, Simulator work (writing, running and debugging UI cases) took about
70% of the working time, and a task stalled 12.8 h waiting on UI choices (KICKOFF 2026-10-14).

- Before an implementation task starts, put every UI choice it can foresee on the design canvas
  and get the answers; a task does not start with open UI questions.
- Each implementation task writes the UI cases for the screens it changes, in the same task. Do not
  collect cases into a separate task at the end.
- UI checks run at milestones, not per PR. Every PR runs the fast checks (`bun test`, `tsc`, lint on changed files,
  `format:check`, `check-specs`, `check-story-map`; CI's `supabase` job adds pgTAP, `test:deno` and `test:stack` on a fresh
  stack) and `bun run verify:smoke` (a few core cases, zh-Hans light). UI cases for changed screens are still written in the same task, but tasks do not run them:
  the feature's cases (new and changed, chosen as below) run once, together, when the feature's last task is done, and
  a fix round reruns only what it touched. Reason: per-task runs and reruns repeated the slowest step (user,
  2026-10-29). A milestone (a feature area done, for example payment, bounty or carpool, and before each TestFlight
  build) runs the selected cases below, then the user's walkthrough; `bun run verify:full` runs when the machine is
  idle (overnight). Reason: Simulator runs dominated each step's time (user, 2026-10-25). Every case declares
  `DEPS = [...]` path prefixes.
- Choose checks from what changed, not from paths alone, and write the selection with its reason in the report.
  `--affected` lists candidates; it is not the selection. Reason: a runner change selected all 72 cases (79 min) and the
  planned milestone ran every case in dark, en and ms whatever had changed (user, 2026-10-28).
  - Logic only: unit tests; no UI case.
  - A screen's layout or copy: that screen's cases in zh-Hans light and in `ms` (`en` for a case without `ms`), as
    `--affected` picks them for a changed `.tsx`. Reason: two #152 faults showed only in en and ms (2026-11-18).
  - Colours, tokens, or a surface drawn over other content: those screens' cases in dark as well.
  - New or changed copy keys: `en` for the cases that show them.
  - Runner or driver: the runner's unit tests, smoke, and one case per touched helper.
  - Motion: one appearance, with video.
- When a check itself is unreliable, find out how to measure the behaviour before changing the check. Reason: the axis
  ring case took three fix rounds, each review finding a deeper timing flaw (2026-10-28).
- Time-box an intermittent failure to 20 minutes. If `log.txt` and the recording show an outside
  cause, record it in the ledger and move on; if not, report what is known and ask.

## Conventions

- Conventional Commits with scope: `feat(bounty): ...`, `fix(auth): ...`.
- Components under 300 lines, files under 500 lines. No comments unless they explain
  unexpected behaviour or a hidden constraint.

## Rules from incidents

- A physical iPhone is never wiped, rebooted, unpaired or cleared of apps without the owner; a PreToolUse hook
  (`scripts/block-device-destructive.ts`) blocks `devicectl` uninstall, reboot, erase and unpair and `ideviceinstaller -U`.
  Check storage before every install, not once per device loan: `devicectl` cannot read free space, so the first
  install of each build is the check, and a script stops on the first failed install and prints its error. Nothing on
  the phone is deleted to make room; report to the owner instead. Reasons: a measuring agent short of storage
  uninstalled Tapiro and rebooted the owner's 13 Pro Max, which then sat at the passcode screen out of reach; later six
  Release reinstalls used up the more than 1 GB that Settings showed, and a script that hid install errors recorded five
  runs against nothing (2026-11-21).
- Parallel agents and sessions work in their own `git worktree`; never switch branches in the main checkout. Reason:
  another session's checkout landed two commits on local `main` (2026-10-31).
- Keep at least 15 GB free disk before iOS Release builds. Reason: parallel prototype
  builds filled the disk and the working directory was lost (2026-10-04).
- CI caches CocoaPods. Reason: Rive's `pod install` downloads a 122 MB xcframework and
  failed once with a TLS error.
- Keep `eslint` on major 9. Reason: `eslint-plugin-react` (via `eslint-config-expo`) does not
  support ESLint 10; `expo lint` crashed with `contextOrFilename.getFilename is not a function`.
- `tsconfig.json` lists global type packages in `types` (currently `bun`). Reason: TypeScript 6
  no longer loads `@types/*` automatically; `bun:test` failed to resolve until it was listed.
- UI cases start scenes with the launch argument `-uiVerifyScene <id>`, never `simctl openurl`.
  Reason: custom-scheme deep links raise the system "Open in Tapiro?" prompt and block the run.
- After `expo prebuild`, point `NODE_BINARY` in `ios/.xcode.env.local` at a current Node (Homebrew).
  Reason: `pod install` writes the first `node` on PATH (Node 18 here); the Xcode bundle failed.
- Keep the root `ThemeProvider` in `src/app/_layout.tsx`, and every case asserts appearance with
  pixels. Reason: removing it left the navigation bar white in dark mode while all AX
  assertions passed; only a screenshot showed it.
- Lint changed files with `bun run lint:changed <base>` (default `origin/main`): it lists committed, staged, unstaged
  and new files since the base, puts Homebrew Node first and runs `bun run lint`, which checks Node >= 20.19.4. Do not
  build file lists in the shell. Reasons: under Node 18 `bunx expo lint` exits 0 without linting, a false pass; shell
  constructs such as zsh `${(f)...}` arrays cannot be parsed by the permission check and stop every agent for approval
  (2026-10-29).
