# WIP
This document is a work in progress

# Backporting Policy

Backports ensure that critical fixes and stability improvements can be delivered to supported Camunda Helm Chart releases without introducing regression risks or inconsistent behavior. Backporting should be done carefully and only within actively [supported versions](https://confluence.camunda.com/spaces/HAN/pages/245400921/Standard+and+Extended+Support+Periods).

## What Can Be Backported

Backports should be limited to safe, non-breaking updates that improve stability or user experience while preserving existing functionality. The following types of changes are: 

- **Bug Fixes:** Corrections for issues that cause Helm deployment failures, runtime errors, or incorrect behavior compared to previous expected functionality.
- **Usability Improvements:** Enhancements that improve chart maintainability or user experience, provided they do not affect runtime behavior after upgrade.

## What Should Not Be Backported

Certain changes must not be backported to stable or released Helm Charts, as they risk altering the expected deployment or upgrading experience:

- **Behavior Changes:** Any modification that changes chart behavior, resource definitions, or output manifests when using the same values.yaml input.
- **New or Updated Features:** Introducing or altering configuration options (especially under values.yaml), even if useful, should only be included in the new major chart version.
- **Dependency Upgrades with Breaking Impact:** Subchart or dependency upgrades (e.g., Bitnami charts) that may introduce breaking changes should only occur as part of forward-looking releases, not backports.
- **Breaking Changes:** Any modification that requires user intervention, alters the stable API surface, or violates backward compatibility must never be included in a backport.


# General Guidance

Backports must be minimal and focused on corrective action. Prefer smaller PRs targeting specific issues.

All backports should maintain consistent behavior across supported versions to ensure predictability during upgrades.

Each backport PR should include clear labeling (for example, `backport/<release>`) and link to the original fix or discussion for traceability.

Backported changes follow the same testing and documentation requirements as any mainline contribution. Meaning the CI must pass and any altered functionality must be covered by tests.



