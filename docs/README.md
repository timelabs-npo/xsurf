# xsurf: start here

**For an incoming technical lead.** xsurf is a native iPhone arcade game, not a social feed or a 3D editor. The aim is a beautiful 30–45 second downhill ride a player wants to repeat, even offline and with no knowledge of the world.

## Read in this order

1. [Product and roadmap](ROADMAP.md): the game loop, first audience hypothesis, decisions and milestones.
2. [Architecture and development](ARCHITECTURE.md): where the simulation, renderer, UI, creator tools and X integration live.
3. [Build and TestFlight status](RELEASE_STATUS.md): what's in internal TestFlight, what CI actually proved and what remains unverified.

## First hour

- Read the [arcade contracts](ARCADE_CONTRACTS.md), then start with `SurfSimulation.swift`, `ArcadeSession.swift` and `ArcadeSceneController.swift`.
- Run the Swift package tests and launch the Roomwave scheme on a Mac. For a physical-device review, use the identified internal TestFlight build, if separately invited, and record device, iOS version and build number.
- Play one route before reviewing the backlog. Note where the first gesture clicks, where the track becomes hard to read and whether the result makes you immediately want to retry.
- Review the existing test-only PR for pause/resume and the separate Afterglow candidate; don't combine them just to get a larger release.

The repo is public for read-only orientation. GitHub write access and Apple/TestFlight access are separate decisions. Reading these docs does not require either one. Do not send secrets, raw scans, photos, or private tester data in issues.

## Reference material

[Gameplay contracts](ARCADE_CONTRACTS.md) · [Acceptance criteria](ARCADE_ACCEPTANCE.md) · [Internal beta](INTERNAL_BETA.md) · [Release operations](TESTFLIGHT_DELIVERY.md) · [External beta checklist](PUBLIC_BETA.md) · [X integration](TWITTER_SURFER.md) · [Privacy](PRIVACY.md) · [Avatar and asset credits](AVATAR_ASSETS.md)

Older documents and archived branches describe the original Roomwave pilot and intermediate builds. They are useful history, not the current release status. Start with this handoff for entry points and priorities.
