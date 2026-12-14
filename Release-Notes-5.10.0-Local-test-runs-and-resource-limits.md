# Local test runs and resource limits

- Check an eligible, verified gate result before joining the heavy task queue.
  A cold run, an unknown command, a policy change or a release still goes
  through admission. Queued tasks recheck device limits before reserving
  resources. Nested tasks share their root's budget.
- On Linux, a full local Core run reports progress at 15 minutes and stops
  at 30 minutes. The default outer gate allows two more minutes for startup
  and cleanup. Shorter explicit deadlines still apply. A failed assertion
  remains a failure even when another test hangs.
- Close Portal test browsers and child processes when startup or teardown
  fails. The Portal gate retains its 30-minute limit.

[Version directory](Release-Notes-5.10.0)

Related modules

- [Getting started and documentation](Release-Notes-5.10.0-Getting-started-and-documentation)
- [User controls and host guidance](Release-Notes-5.10.0-User-controls-and-host-guidance)
- [Work status and handoff](Release-Notes-5.10.0-Work-status-and-handoff)
- [Dependency security](Release-Notes-5.10.0-Dependency-security)
- [Portal library selection](Release-Notes-5.10.0-Portal-library-selection)
- [Upgrade and recovery](Release-Notes-5.10.0-Upgrade-and-recovery)
