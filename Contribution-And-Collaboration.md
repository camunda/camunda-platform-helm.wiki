# WIP
This document is a work in progress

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
