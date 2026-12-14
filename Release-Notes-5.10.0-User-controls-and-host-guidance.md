# User controls and host guidance

- Use `user-switch --action status` to check your account on this device.
  The `disable` and `enable` actions pause and resume Einzbern for all your
  projects on the device. Your project records stay in place.
- Use `guide --host codex --action work` for instructions specific to an action.
  The skill can reuse relevant context instead of repeatedly loading the same
  project records.
- Confirming a task in Codex keeps the current conversation in charge. A
  separate Economy coordinator requires an explicit choice. The optional
  device setting `execution.ignoreTiers` lets the host choose models while
  preserving saved tiers, permissions and resource limits.

[Version directory](Release-Notes-5.10.0)

Related modules

- [Getting started and documentation](Release-Notes-5.10.0-Getting-started-and-documentation)
- [Work status and handoff](Release-Notes-5.10.0-Work-status-and-handoff)
- [Dependency security](Release-Notes-5.10.0-Dependency-security)
- [Portal library selection](Release-Notes-5.10.0-Portal-library-selection)
- [Local test runs and resource limits](Release-Notes-5.10.0-Local-test-runs-and-resource-limits)
- [Upgrade and recovery](Release-Notes-5.10.0-Upgrade-and-recovery)
