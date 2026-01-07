# Contribution and Collaboration Guidelines

The Camunda Helm Chart is the integration point between the Camunda application components and Kubernetes. To maintain consistency, reliability, and ownership boundaries, contributions from application teams should follow a structured collaboration process. This ensures all configuration, feature, and bug-fix changes align with established review, testing, and documentation standards.

## When App Teams Should Contribute Independently

App teams are expected to contribute directly when changes primarily affect their application configuration, such as:

- Adjustments to the ConfigMap or application-specific configuration fields.
- Additions of new configuration properties to values.yaml or related templates.
- Adding or updating secret references (for example, credential or endpoint configurations).

Larger architectural or user-facing changes, such as new components or features that affect multiple components, should always be designed and implemented in collaboration with the Distribution team.

## General Collaboration Workflow

### Initiate Discussion (PDP/Kickoff):

For any major change, the process begins with a design discussion (PDP or kickoff meeting). The intent is to define the change scope, clarify responsibilities, and ensure alignment with existing Helm and Kubernetes design 

### Determine Ownership:
Depending on the nature of the change, either:

- The Distro team implements the change directly.
- The app team member creates the implementation, while the Distro team acts as reviewer and owner of Helm-related concerns.

The Distro team remains the final reviewer and approval authority for all Helm Chart modifications.

### Propose an Issue:
Each contribution begins with a GitHub issue describing:

- Context and motivation.
- The configuration or feature change.
- Expected impact on existing values or manifests.
- Linked documentation or references (if available).

### Alignment and Pull Request (PR):
Once agreed, the App team raises a PR referencing the issue. The Distro team participates during design review and functional validation stages to ensure chart consistency.

## Contribution Policy
### Configuration Documentation

Before adding or modifying any configuration in the Helm Chart, contributors must ensure the change is properly documented.

- Ideally, the configuration property should already be reflected in the user documentation.
- At minimum, a GitHub issue must describe the property clearly—its purpose, effect, default behavior, and any important constraints.

This requirement serves as a hard contribution criterion. Self-Managed engineers review documentation clarity as part of the code review process. Through this step, reviewers also deepen understanding of how the application integrates with its Helm configuration.

> [!NOTE]
> Configuration values represent the main handover point between the application and the Helm Chart. Clear, accurate documentation ensures maintainability and shared understanding across teams.

### New Applications: Minimal Requirements

Minimum Requirements for Adding a New Application to the Helm Charts

To ensure consistency and operational reliability across all components shipped within the Camunda Platform Helm Chart, any new application introduced into the chart must meet a set of minimal, mandatory requirements:

1. Enable/ Disable Flag (`enabled`): Allows users to explicitly opt-in to running the component, avoids accidental deployments, and ensures backward compatibility in chart upgrades.
2. Environment Variable Configuration: Allows users to configure runtime behavior without modifying template files.

```yaml
<appName>:
  env: {}
```

3. TLS / Java Keystore (JKS) Integration: Provides consistent TLS behavior across all chart components and ensures secure communication patterns are applied uniformly.

```
<appName>:
  tls:
    enabled: false
    existingSecret: ""
    jks: 
      secret:
        existingSecret: ""
        existingSecretKey: ""
        inlineSecret: ""
```
 
### Pull Request Requirements

Every pull request (PR) related to Helm Chart changes must adhere to the following checklist:

- Linked issue: Every PR must reference a clearly described GitHub issue.
- Unit tests: Changes should include or update corresponding unit tests where applicable.
- Documentation updates: User or technical documentation must reflect configuration or behavior changes.
- Passing CI: All CI checks must pass successfully before merge.
- Code review: At least one formal review must be completed and approved.
- Atomic changes: Aim for small, focused PRs that address a single issue or configuration change to simplify review and reduce merge complexity.

### Helm version

To have a smooth contribution experience, before working on a new PR make sure to use the exact Helm version that's currently used in the repo.

Helm version is set in the [.tool-versions](https://github.com/camunda/camunda-platform-helm/blob/main/docs/.tool-versions) file, so you can use the [asdf version manager](https://github.com/asdf-vm/asdf) to install Helm locally or just install the same version manually.

To install the Helm version that's used in this repo using asdf, in the repo root, run:

```
make tools.asdf-install
```
## Backporting Policy

Backports ensure that critical fixes and stability improvements can be delivered to supported Camunda Helm Chart releases without introducing regression risks or inconsistent behavior. Backporting should be done carefully and only within actively [supported versions](https://confluence.camunda.com/spaces/HAN/pages/245400921/Standard+and+Extended+Support+Periods).

### What Can Be Backported

Backports should be limited to safe, non-breaking updates that improve stability or user experience while preserving existing functionality. The following types of changes are: 

- **Bug Fixes:** Corrections for issues that cause Helm deployment failures, runtime errors, or incorrect behavior compared to previous expected functionality.
- **Usability Improvements:** Enhancements that improve chart maintainability or user experience, provided they do not affect runtime behavior after upgrade.

### What Should Not Be Backported

Certain changes must not be backported to stable or released Helm Charts, as they risk altering the expected deployment or upgrading experience:

- **Behavior Changes:** Any modification that changes chart behavior, resource definitions, or output manifests when using the same values.yaml input.
- **New or Updated Features:** Introducing or altering configuration options (especially under values.yaml), even if useful, should only be included in the new major chart version.
- **Dependency Upgrades with Breaking Impact:** Subchart or dependency upgrades (e.g., Bitnami charts) that may introduce breaking changes should only occur as part of forward-looking releases, not backports.
- **[Breaking Changes](https://github.com/camunda/camunda-platform-helm/wiki/Breaking-Changes):** Any modification that requires user intervention, alters the stable API surface, or violates backward compatibility must never be included in a backport.


### General Backporting Guidance

Backports must be minimal and focused on corrective action. Prefer smaller PRs targeting specific issues.

All backports should maintain consistent behavior across supported versions to ensure predictability during upgrades.

Each backport PR should include clear labeling (for example, `backport/<release>`) and link to the original fix or discussion for traceability.

Backported changes follow the same testing and documentation requirements as any mainline contribution. Meaning the CI must pass and any altered functionality must be covered by tests.
