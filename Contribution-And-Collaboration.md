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

### Helm Documentation

The `values.yaml` file follows Helm's best practices https://helm.sh/docs/chart_best_practices/values/

This means:

- Variable names should begin with a lowercase letter, and words should be separated with a camelcase.
- Every defined property in values.yaml should be documented. The documentation string should begin with the name of the property that it describes,
  and then give at least a one-sentence description

We are using [bitnami/readme-generator-for-helm](https://github.com/bitnami/readme-generator-for-helm)
to generate the Helm chart values docs from the values file. Ensure to follow the same convention of the tool.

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

## Tests

> [!NOTE]
>
> For more details about Helm chart testing read the following blog post:
> [Advanced Test Practices For Helm Charts](https://medium.com/@zelldon91/advanced-test-practices-for-helm-charts-587caeeb4cb).

In order to make sure that the Helm charts work properly and that further development doesn't break anything we introduced tests for the Helm charts.
The tests are written in Golang, and we use the [Terratest framework](https://terratest.gruntwork.io/) to write them.

We separate our tests into two parts, with different targets and goals.

1. **Template tests** (unit tests), verify the general structure. Is it YAML conform, has it the right value/structure if set, do the default values not change or are set at all?
2. **Integration tests**, verify whether I can install the charts and use them. This means, are the manifests accepted by the K8 API and does it work? (it can be valid YAML but not accepted by K8s). Can the services reach each other and are they working?

**For new contributions it is expected to write new unit tests, but no integration tests.** We keep the count of integration tests to a minimum, and the knowledge for writing them is not expected for contributors.

Tests can be found in the chart directory under `test/`. For each component, we have a sub-directory
in the `test/` directory.

To run the tests, execute `make go.test` on the root repository level.

### Unit Tests

As mentioned earlier, we expect unit tests on new contributions. The unit tests (template tests) are divided into two parts,
golden file tests and explicit property tests. In this section, we want to explain when which test type should be used.

#### Golden Files

We write new golden file tests, for default values, where we can compare a complete manifest with its properties.
Most of the golden file tests are part of the `goldenfiles_test.go` to the corresponding sub-chart testing directory.
For an example see `/test/zeebe/goldenfiles_test.go`.

If the complete manifest can be enabled by a toggle, we also write a golden file test. This test is part of `<manifestFileName>_test.go` file. The `<manifestFileName>` corresponds to the template filename we have in the sub-chart `templates` dir. For example, the Prometheus `templates/service-monitor.yaml` can be enabled by a toggle. This means we write a golden file test in `test/servicemonitor_test.go`.

To generate the golden files run `go.test-golden-updated` on the root level of the repository.
This will add a new golden file in a `golden` sub-dir and run the corresponding test. The golden files should also be named related to the manifest.

#### Properties Test

For things that are not per default enabled or set we write a property test.

Here we directly set the specific property/variable and verify that the Helm chart can be rendered and the property is set correctly on the object. This kind of test should be part of a `<manifestFileName>_test.go` file. The `<manifestFileName>` corresponds to the template filename we have in the sub-chart `templates` dir. For example, for the Zeebe statefulset manifest we have the test `test/zeebe/statefulset_test.go` under the `zeebe` sub-dir.

It is always helpful to check already existing tests to get a better understanding of how to write new tests, so do not hesitant to read and copy them.

### Test License Headers

Make sure that new go tests contain the Apache license headers, otherwise, the CI license check will fail. For adding and checking the license we use [addlicense](https://github.com/google/addlicense). In order to install it locally, simply run `make go.addlicense-install`. Afterward, you can run `make go.addlicense-run` to add the missing license header to a new go file.

## Backporting Policy

Backports exist to deliver **critical fixes and stability improvements** to **actively supported** Camunda Helm Chart releases, while minimizing regression risk and avoiding surprising changes for users.

**Golden rule:** _If upgrading to a patch release changes a user’s deployment in an unexpected way, the backport failed._

Backporting must only be performed within actively supported versions as defined by the [Standard and Extended Support Periods](https://confluence.camunda.com/spaces/HAN/pages/245400921/Standard+and+Extended+Support+Periods).

### Quick decision flow

```mermaid
graph TD
    Start([Backport candidate]) --> V{Supported version?}
    V -- No --> End([Archive: not supported])

    V -- Yes --> R{New key in<br/>values.yaml?}
    R -- Yes --> Reject([Reject: structural change])

    R -- No --> M{Rendered output changes?}
    M -- Yes --> B{Fixes documented bug?}
    B -- No --> Reject
    B -- Yes --> Approval([Maintainer approval])

    M -- No --> Test{Golden tests<br/>match?}
    Test -- No --> Reject
    Test -- Yes --> Approval
```

### What we backport

We backport only changes that are **safe and predictable**:

- **Vital:** security fixes and “won’t install / won’t start” problems.
- **Functional:** logic/template fixes or documentation fixes that **do not change the chart API**.

### What we do *not* backport

We reject backports that are likely to surprise users:

- **Structural:** anything that adds/changes config surface (especially new keys/toggles in `values.yaml`) or big dependency upgrades.
- **Anything requiring manual intervention:** if users must run commands or edit/delete resources, it’s a migration and must wait for a minor/major release.
- **Unexpected manifest changes:** if the rendered output changes in places unrelated to the bug fix, it’s blocked.

### General Backporting Guidance

Backports must be minimal and focused on corrective action. Prefer smaller PRs targeting specific issues.

All backports should maintain consistent behavior across supported versions to ensure predictability during upgrades.

Each backport PR should include clear labeling (for example, `backport/<release>`) and link to the original fix or discussion for traceability.

Backported changes follow the same testing and documentation requirements as any mainline contribution. Meaning the CI must pass and any altered functionality must be covered by tests.


### Backporting commits in subdirectory versioning

#### format-patch

git format-patch will export the git commits to a series of patch files that can be applied to a different branch or a different sub directory.

To export the last 3 commits as patch files, run:

```bash
git format-patch HEAD^3
```

New files will be created starting with `0001-`, `0002-`, etc.

#### applying patch files without AI

Suppose you have a patch file `0001-refactor-web-modeler-make-webapp-memory-config-dynam.patch` that you want to apply to the `charts/camunda-platform-8.7` directory.

```bash
git apply -p3 --directory=charts/camunda-platform-8.7 0001-refactor-web-modeler-make-webapp-memory-config-dynam.patch
```

In many cases, this will apply cleanly, but if the command does not work, you can try using OpenCode or your editors AI integration.

#### applying patch files with AI

If you have an AI tool integrated into your IDE, a query you can use is:

```
I have exported commits as patch files starting with 000*.patch using git format-patch. Please apply the patch to the charts/camunda-platform-8.7 directory.
```

## Deprecation Policy

**Default rule**: Customers upgrading within the same major version must not be forced to change values immediately. Deprecations can be introduced in minor releases, but removals must only happen in the next major release of the Helm Charts (or a clearly announced exceptional case, see [Breaking Changes](https://github.com/camunda/camunda-platform-helm/wiki/Breaking-Changes)).

Major chart releases follow Camundas release cycle

### Required steps

**1. Annotate in values.yaml**

- Add a comment: `DEPRECATED since vX.Y.Z; remove in vNextMajor; use instead: ...`
- Emit a warning during install/upgrade if a deprecated key is set:
   - old key, replacement/new format, removal version
   - if both old+new are set: new wins + warning (deterministic behavior)

**2. Update Docs**

- Release notes: Add “Deprecation” to release notes section with mapping (old → new) and removal version.
- Upgrade guide: mention the deprecation with before/after snippets and removal version.
- README/examples must use the new format only.
- Communication: notify PM and #engineering, #qa (and Support if customer action is required).


**3. Removal (next MAJOR only; if possible as bulk)**

_Note: Deprecated items should be removed in bulk in the next major release whenever possible._

- Delete compatibility logic + docs references.
- If old keys still used: fail fast with a clear error pointing to upgrade guide.
- Update guide: List removed deprecations and link to the prior deprecation entry.
- Communication: notify PM (GTM; optional blog/community post for broad impact) and #engineering.

