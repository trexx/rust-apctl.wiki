These pages are about why apctl works the way it does. None of them has steps to follow;
they give the background that makes the guides and the reference make sense.

- [About apctl and the APs](About-apctl-and-the-APs): how apctl takes the place of the
  official controller, and why the APs don't notice.
- [About shadow mode](About-shadow-mode): learning a site from a capture, and the dry run
  that compares configs before you switch.
- [About Channel AI](About-Channel-AI): how its nightly plans weigh channels, widths and
  power, and where they hold back.
- [About DFS channels](About-DFS-channels): the 5 GHz channels shared with radar, what they ask of
  an AP, their power limits, and how apctl treats them.
- [About restarts and health checks](About-restarts-and-health-checks): why apctl ends itself to be started
  again, and why that shapes its probes.
- [About secrets in apctl](About-secrets-in-apctl): where the AP keys, Wi-Fi passphrases and the
  account live, and what each file you handle exposes.
