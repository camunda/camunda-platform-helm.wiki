## Defining a Breaking Change

A breaking change is any change that breaks a previously stable interface/contract and requires user action to upgrade.

### Helm chart “Public API”

For the Camunda Helm chart, _the stable interface is `values.yaml`_: user-provided values are rendered by Helm templates into Kubernetes manifests. A change is breaking if it changes how existing `values.yaml` inputs map to rendered manifests in a way that is not backward compatible.

### Classifying changes (examples)

* **Feature:** Add a new optional values.yaml field that does not change existing behavior.
   * _Example_: add an optional metrics section or a new env-var toggle.
* **Bug:** A defect that forces users to apply mitigations (overrides/workarounds) to get expected behavior.
   * _Example_: users must set a specific env var or template override to avoid incorrect behavior.
* **Breaking change:** Remove/rename an existing field, or change its meaning/defaults such that upgrades require user updates.
   * _Example_: deprecate a values.yaml key without backward compatibility.

#### Unstructured Fields

A more nuanced discussion arises with unstructured fields, such as <component>.env. These allow users to inject arbitrary environment variables into the Camunda platform components (e.g., Operate, Tasklist, or Zeebe). Because these overrides fall outside Helm’s awareness or validation scope, they introduce a level of variability that can affect upgrade stability. For example, if a user overrides an environment variable to work around a previous limitation and a subsequent Helm chart update or upstream Camunda release resolves that limitation internally, the existing override may conflict with the new behavior.

From a versioning and stability standpoint, this scenario does not constitute a breaking change in the Helm chart’s API. The core capability—the ability to define environment variable overrides—remains stable. However, the functional outcome in the application layer may differ, and if that behavior deviates from expectations, it should be treated as a bug, not a breaking API change.

Framing stability in this way helps maintain consistency in the Camunda Helm Chart release process, ensuring that users can rely on values.yaml as the stable interface while understanding the inherent risks of unstructured overrides and Helm’s limitations in validating them.

## Breaking Change Policy for Helm Charts

- **Default rule:** Breaking changes are **not allowed in released (non-alpha) patch updates** (e.g., app versions releases `8.9.1 → 8.9.2`). Changes to the `values.yaml` schema, configuration structure, or rendering logic must be backward compatible.
   - _Exception:_ A breaking change in a released patch update is allowed only for a critical fix (major bug or security issue) where not changing would leave users severely broken or insecure. 

### Allowed cases

- **Alpha charts:** Breaking changes are allowed in alpha Helm charts (e.g., 8.9-alpha3 → 8.9-alpha4). Alpha releases are for development/testing and do not guarantee stability.
- **Minor app versions:** Breaking changes are allowed between minor app versions (e.g., 8.8 → 8.9) when necessary, but must follow the **Breaking Change Checklist**.

## Breaking change checklist 

#### Approval / alignment

1. Align with PM (scope, rationale, customer impact, target version).
2. Notify and align with affected stakeholder teams.
3. Proceed only once PM approved and stakeholder teams explicitly acknowledged.

#### Tracking

4. Mark the change as breaking in the issue and PR (label `breaking-change` + clear description).

#### Documentation

5. Prepare and merge documentation describing:
- what changed (breaking behavior)
- required customer actions/ migration steps

#### Release communication

6. Update and publish
- Add release notes (breaking change callout)
- Add upgrade guide (steps + links to docs)
- Add release announcements (link to docs/ migration guidance)
- merge PR

## Communicating Breaking Changes

When planning or introducing a breaking change in the Helm chart, follow this communication protocol:

1. **Align with Product Management before the change** in [#team-self-managed-and-pm](https://camunda.slack.com/archives/C05H6R2DXUY).
   - Product Management must acknowledge the change and will own and lead downstream communication to the broader organization, including Go-To-Market (GTM) and field teams, ensuring messaging is consistent and well coordinated.
   - Do not proceed with the change until acknowledgements from Product Management
2. Inform dependent testing teams
   - Notify the InfraEx team. 
   - Notify the Reliability Testing team (ping @ask-reliability-testing-team in #ask-orchestration-cluster
   - Notify the QA team in [#team-distribution-and-qa](https://camunda.slack.com/archives/C06BN4SRB6C)

Proceed with the change only after receiving acknowledgment and confirmation of alignment from Product Management and the affected teams.
These teams rely on the Helm charts for their testing and release processes, so coordination is mandatory.

### Broadcast General Awareness

Once alignment is confirmed, post an FYI announcement in the following Slack channels to notify the wider engineering organization:

- [#engineering](https://camunda.slack.com/archives/C01H4NG9XDY)
- [#team-tech-gtm](https://camunda.slack.com/archives/C03N6LM5QVD)

Ensure that all messages include a concise summary of the change, its impact, and expected timelines.