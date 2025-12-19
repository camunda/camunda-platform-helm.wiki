## Defining a Breaking Change
The concept of a breaking change is closely tied to the notion of a stable API—that is, a defined interface whose inputs and outputs are expected to behave consistently across versions. In traditional HTTP REST API design, the stable API is the contract between clients and servers: identical JSON inputs should yield the same outputs. A breaking change occurs when this contract is violated, such as when clients must modify their requests because field names, types, or required parameters have changed.

In the context of the Camunda Helm Chart, the same concept applies but with a different kind of interface. Here, the stable API is represented by the values.yaml file. This file defines structured configuration fields that, when processed through Helm’s templating engine, render deterministic Kubernetes manifests. Any modification that changes how user-provided values in values.yaml map to rendered manifests can be considered in terms of stability and compatibility.

## Examples of Classifying Changes:

- Feature: Introducing a new, optional field in values.yaml that extends functionality without altering existing behavior.
    - Example: Adding a new configurable section for metrics or a new environment variable toggle.

- Breaking Change: Removing or renaming a previously defined field, or altering its semantics in a way that requires user intervention to upgrade.
    - Example: Deprecating an existing values.yaml key without providing backward compatibility.

- Bug: A defect that requires users to apply temporary mitigations—such as adding a specific environment variable or custom override—to maintain expected behavior.

## Unstructured Fields

A more nuanced discussion arises with unstructured fields, such as <component>.env. These allow users to inject arbitrary environment variables into the Camunda platform components (e.g., Operate, Tasklist, or Zeebe). Because these overrides fall outside Helm’s awareness or validation scope, they introduce a level of variability that can affect upgrade stability. For example, if a user overrides an environment variable to work around a previous limitation and a subsequent Helm chart update or upstream Camunda release resolves that limitation internally, the existing override may conflict with the new behavior.

From a versioning and stability standpoint, this scenario does not constitute a breaking change in the Helm chart’s API. The core capability—the ability to define environment variable overrides—remains stable. However, the functional outcome in the application layer may differ, and if that behavior deviates from expectations, it should be treated as a bug, not a breaking API change.

Framing stability in this way helps maintain consistency in the Camunda Helm Chart release process, ensuring that users can rely on values.yaml as the stable interface while understanding the inherent risks of unstructured overrides and Helm’s limitations in validating them.

## Breaking Change Policy for Helm Charts

Breaking changes are permitted in alpha Helm charts, as these charts are explicitly designated for development and early testing purposes. Their APIs are not guaranteed to remain stable between releases.

For released Helm charts, breaking changes are not permitted as part of regular updates. Changes to the values.yaml schema, configuration structure, or rendering logic must be backward compatible to protect users relying on upgrade stability.

An exception applies only when introducing a critical fix for a major bug—that is, when not performing the change would leave users in a severe broken or insecure state. In such rare cases, the breaking change must be aligned prior to with all stakeholders (PM, other stakeholder teams, ...) and:
1. Clearly marked as breaking in the issue and PR
1. Documented and visible in the release notes
1. Informed and added to the migration guidance
1. Major versioning rules must be followed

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