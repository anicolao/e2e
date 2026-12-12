# Prompts

Development prompts from Andrew Nicolao, recorded 2026-10-23. These entries cover the initial analysis, document drafts, revisions, and repository setup.

Result: initial commit on `main` in `anicolao/e2e` (direct bootstrap; no PR).

## 1

```text
Our goal is to design an e2e skill and tools framework that enables my programs to achieve the same level of e2e certainty they have today while offloading image storage (and possibly image generation) to github runners and github repos that are not directly the same repos as the repos that rely on those baselines. For starters, review ../food and ../games/quortextt to see how the E2E_GUIDE.md specifies the kinds of functionality I expected originally. Then look at ../pantheon for an example of how this has become a huge disk space problem, with that one repository requiring 100Gb or more of space as compared to quortextt's mere 1.5G. The solution I am thinking of is one where perhaps instead of doing a comparison of pixels, the e2e tests capture a snapshot and compare an md5sum to a recorded value for equality: since we hae 0-pixel tolerance, we only need the actual image to analyze it in case of failure. Meanwhile, a CAS of md5sums -> images can contain the actual images in a separate github repo, from which we can fetch just the images we need as we need them to do visual diffs. Other architectures are possible too. Consider alternatives and propose a design option; make no changes, just analyze for now.
```

## 2

```text
ok clearly byte-for-byte equivalence is a stronger guarantee than pixel equivalence, and easier to verify too. Let's build a new system that requires that, since anywhere we are currently doing pixel equivalence should be handled fine? We do not need to satisfy the requirements of all the existing repositories, I will not migrate them. But I do want a system that works for pantheon, so we can use it as a testbed: first of all, that would enable us to recover a lot of wasted disk and repo size, and secondly it's among my most modern projects and can form the baseline for future work and requirements. With those things in mind, let's write E2E_FRAMEWORK_PROPOSAL.md with a design for how this works in general for *new* projects, and an E2E_POC_PANTHEON.md that specifies how we'll test it on that example project.
```

## 3

```text
rewrite for brevity. Avoid references to other projects that aren't involved, schemes that are not chosen (like MD5), things that won't happen taht are already excluded by definitive statements of what will happen (e.g. that pixel similarity can't produce a matching result which is obvious since that won't be byte-for-byte identical). use more casual language, and always use fewer words where possible. Focus on what we will do, never on what we will not do unless necessary to express the alternative. Write a STYLE_GUIDE.md with writing rules so that we can remember how to write good documents later.
```

## 4

```text
can github release artifacts be linked from markdwon in the application repository so that the 'viewer' is just looking at the README.md for the e2e story?
```

## 5

```text
private repositories are out of scope. Remove all requirements relating to them. also look for opportunities to use plainer language: the brevity is good now, but for just one example, we write "Passing captures are discarded after recording their hashes and timings. Passing
verification needs only the application checkout and manifests; baseline image
downloads are zero." when we could write something like "Verifying a screenshot only requires validating the hashes using the manifest, so we don't need to download baselines or store successful comparisons." This alternative is easier to read, more direct, and captures the essential points of the original, right?
```

## 6

```text
OK this plan looks good. We need to record it in a github repo somewhere. The long term plan is for this to be part of https://github.com/machinapractica ... spend a moment to review what to do to set this up for eventual inclusion, then propose where we shoudl make the initial e2e repository.
```

## 7

```text
I think what we're doing replaces @machinapractica/testing
```

## 8

```text
ok
```

## 9

Recorded 2026-10-23 from Andrew Nicolao. Result: framework implementation and Pantheon POC commits on `main`; run evidence is linked from the POC report.

```text
OK let's proceed with the PoC and prove out the framework.
```

## Implementation references

Prompt 9 produced the framework and POC work beginning at [`f7f6403`](https://github.com/anicolao/e2e/commit/f7f6403), including [the independent representative run](https://github.com/anicolao/e2e/actions/runs/39951440547) and [the public image store](https://github.com/anicolao/e2e-baselines). Later commits and experiment results continue under that prompt.

The full-suite results and cloud publication proof are recorded in [`394204c`](https://github.com/anicolao/e2e/commit/394204c).

## 10

Recorded 2026-10-23 from Andrew Nicolao. Result: next-step recommendation; implementation continues under prompt 11.

```text
OK with this framework seeming to work what do you propose is the next step?
```

## 11

Recorded 2026-10-23 from Andrew Nicolao. Result: diagnosing and fixing Pantheon E2E failures; commit references follow.

```text
OK do it
```

Prompt 11 produced the [Pantheon readiness changes](https://github.com/anicolao/pantheon/compare/dfc7f6307b61a8885be870e841d83895811257d1...0ea155fe5898d75ab5dfdfc3b9763dc19171768b), framework diagnostics beginning at [`d5a6af4`](https://github.com/anicolao/e2e/commit/d5a6af4), and [full-suite verification](https://github.com/anicolao/e2e/actions/runs/40025833881).

The lab readiness fix is [`b6f1b59e`](https://github.com/anicolao/pantheon/commit/b6f1b59e). [Emulator 1.22.0](https://github.com/anicolao/e2e/actions/runs/40031763450) and [1.21.0](https://github.com/anicolao/e2e/actions/runs/40031766438) comparisons retain the unresolved latency finding.

## 12

Recorded 2026-10-23 from Andrew Nicolao. Result: four test fixes, runner I/O diagnosis, a bounded RAM workspace, and complete Linux/Mac verification.

```text
keep working until it is all figured out.
```

Prompt 12 produced the [final application fix](https://github.com/anicolao/pantheon/commit/b37e8cefef820dba74dfa2db202cfcd665ae5a8b), [RAM workspace and I/O evidence](https://github.com/anicolao/e2e/commit/ecbc340), and [shared Mac coverage check](https://github.com/anicolao/e2e/commit/211382d). The [full Linux verification](https://github.com/anicolao/e2e/actions/runs/40047998663) and final Mac run pass; measurements and rollout gates are in the [readiness report](poc/pantheon/READINESS.md).

## 13

Recorded 2026-10-23 from Andrew Nicolao. Result: [migration readiness audit](https://github.com/anicolao/e2e/commit/baa56eb). Two rollout gates remain: publishing and backing up the complete active image set, and completing the reviewed baseline-change workflow. No migration PR was opened.

```text
let's put up a PR that migrates patheon to this system, if htere are no blockers.
```

## 14

Recorded 2026-11-13 from the Super Mega Lucky Box implementation conversation. Result: [shared walkthrough viewer PR](https://github.com/anicolao/e2e/pull/1).

```text
OK! I think I am finally ready to approve these visuals! Let's create a public github repo and put this up as the initial commit - gpl v3 - then, using the new/evolving e2e library in ../../e2e for our end to end tests (and updating it as needed) with a viewer like that built for hanami in ../hanami but implemented in the shared e2e library, adn event sourcing like the other game examples (../hanami, ../pantheon, ../istanbul) with full support for all form factors and some gentle candy-crush-esque sound effects for each user choice. Let's put up the initial game as PR1 for review, initially without e2e tests, and after an initial playtest we'll lock it down with e2e screenshots and validation.
```

The viewer addition extends the proposal's review tools into a reusable package export. It preserves application-owned story data and makes verification status explicit. Supermega will initially publish an empty viewer; game e2e tests and baselines follow the user's playtest.

## 15

Recorded 2026-11-13 from the same conversation. Applies to the Supermega application transport; no change to the shared viewer contract.

```text
no sqlite storage, use firebase
```

## 16

Recorded 2026-11-13 from the same conversation. Applies to Firebase provisioning for Supermega; no change to the shared viewer contract.

```text
you can enable it via the CLI
```

## 17

Recorded 2026-12-11 from the Supermega walkthrough review conversation. Shared viewer changes in [PR #1](https://github.com/anicolao/e2e/pull/1).

```text
I want to be able to review walkthroughs without downloading or running anything locally. I also never want screenshots scaled up; by default htey should always be shown at actual size, with a shrink to fit option if they require scrolling for a screen that's too small.
```
