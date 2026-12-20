---
name: c4mate-modeling
description: Model real-world architecture in the c4mate language using its vocabulary, relationship conventions, and C4 levels.
---

# Model architecture with c4mate

Use this skill when creating, reviewing, or extending a c4mate architecture
model. Read [README.md](../../../README.md) for the current language rules and
[the language vocabulary](../../../genesis/3_language.c4m) for available
keywords. The README takes precedence over modeling examples in this skill.
The vocabulary file lists concepts; its placeholder values are not examples
of complete model syntax.

## Workflow

1. Establish the purpose, scope, audience, and desired level of detail. Ask
   about missing information when it would change the architecture materially.
2. Identify the relevant people or organizations, software and infrastructure,
   behavior, information, and goals. Include only what serves the model's
   purpose; distinguish known facts from assumptions.
3. Choose element types based on what each thing represents, not merely its
   name. Use relationships to explain how the things relate, and select C4
   levels deliberately rather than inferring them from element types.
4. Check identities, references, relationship direction, nesting, and effective
   levels against the README. Explain assumptions and unresolved questions
   alongside the model.

## Modeling decisions

These are starting points, not extra language rules. Use the context and
document the choice when more than one interpretation is reasonable.

- A person, organization, or external party acting in the architecture may be
  an `actors` element; a responsibility fulfilled by an actor may be a `roles`
  element. Do not equate an organization with one specific person.
- A software application or one of its structural parts may be a `components`
  element. Use `services` for behavior offered to a consumer, not as a synonym
  for every application or technical deployment.
- Use `processes` for behavior described as a sequence of activities, `events`
  for occurrences, and `data` for information relevant to the architecture.
  Model details only when they help answer the intended questions.
- A component that uses a service can list that service under `consumes`.
  An element that accesses information can list the information under
  `accesses`. Put the relationship on the owner described by the README;
  do not reverse it just to match the direction of an arrow in a diagram.
- Use nesting only when the containment and its implicit relationship are
  appropriate. Nesting does not itself establish a C4 level change: apply the
  level rules in the README.
- Do not assume that `systems` means every software system: the vocabulary
  derives it from ArchiMate's system software concept. Consult the genesis
  files when the distinction matters.

## Example: an application consuming a service

For a model whose known facts are that an order application uses a payment
service and that the service accesses payment data, a minimal representation
is:

```yaml
components:
  - name: OrderApplication
    consumes:
      - ref: /services/PaymentService
services:
  - name: PaymentService
    accesses:
      - ref: /data/PaymentData
data:
  - name: PaymentData
```

The references identify elements at the model root. This example does not
assert who owns or deploys the service, how payments flow, or which parties
are external. Ask or record an assumption before adding such details.

## Incomplete language rules

Do not silently choose semantics that the specification leaves open. In
particular, the default relationship for nested element types and the starting
point for resolving relative references are not yet fully specified. Prefer
absolute references in examples; when the meaning of nesting matters, surface
the unresolved default rather than guessing it. Do not claim a model has been
validated unless an actual validation tool or check was run.
