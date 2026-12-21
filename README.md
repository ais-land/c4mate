# c4mate
Enterprise Architecture as Code language combining ArchiMate and C4

## AI-assisted modeling

The [c4mate modeling skill](.agents/skills/c4mate-modeling/SKILL.md) provides
practical modeling guidance alongside the language rules below. Open this
repository in an agent that supports project skills in `.agents/skills` to make
the skill available. Depending on the tool, you may need to select it explicitly
or restart the agent after cloning.

Tools that do not discover `.agents/skills` can still use the guidance by
reading the skill file and its referenced files. Discovery and invocation
depend on the tool and its configuration.

## Language development

The [genesis](genesis/) directory presents the stages of deriving the language vocabulary from [ArchiMate 3.1](https://pubs.opengroup.org/architecture/archimate31-doc/). The vocabulary is also compatible with ArchiMate 4, subject to the intentional consolidations below. If you want to be strictly compliant, you can just avoid keywords for elements removed in ArchiMate 4 (`interactions`, `constraints`, `contracts`, `gaps`, `representations`). The files list keys in YAML syntax; their placeholder values do not yet define model syntax or behavior.

### 1. Full ArchiMate set

[1_full.c4m](genesis/1_full.c4m) lists ArchiMate 3.1 elements, relationships, and relationship connectors. Comments give each concept's category, original name, and inheritance path. Physical elements belong to the Technology layer. Relationships and connectors are distinct kinds of concepts, not elements.

### 2. Consolidation

[2_consolidation.c4m](genesis/2_consolidation.c4m) simplifies names and merges selected elements. Each key retains comments for all its source concepts, including their inheritance paths.

- Remove the `business_`, `application_`, `technology_`, and `implementation_` prefixes. Merge elements with the same remaining name, such as the three kinds of process as `process` and the four kinds of event as `event`.
- Merge `value_stream` into `process`.
- Merge `communication_network` and `distribution_network` into `network`.
- Rename `course_of_action` to `course`, `work_package` to `work`, `system_software` to `system`, and `data_object` to `data`.

### 3. Language vocabulary

[3_language.c4m](genesis/3_language.c4m) groups the consolidated elements as Composite, Active Structure, Passive Structure, Behavior, Motivation, and Strategy. The merged `processes`, including Value Stream from Strategy, is placed in Behavior.

- Composite: `products`, `plateaus`, `groupings`, `locations`
- Active Structure: `actors`, `roles`, `collaborations`, `interfaces`, `components`, `nodes`, `devices`, `systems`, `paths`, `networks`, `equipment`, `facilities`
- Passive Structure: `objects`, `contracts`, `representations`, `data`, `artifacts`, `materials`, `deliverables`, `gaps`
- Behavior: `processes`, `functions`, `interactions`, `events`, `services`, `works`
- Motivation: `stakeholders`, `drivers`, `assessments`, `goals`, `outcomes`, `principles`, `requirements`, `constraints`, `meanings`, `values`
- Strategy: `resources`, `capabilities`, `courses`

Relationship keywords are written on the element that owns the relationship list. The description determines whether the owner relates to the listed elements or the listed elements relate to the owner. Composition is represented by nesting elements rather than by an explicit `composition` keyword. The other relationship names describe that convention:

- `aggregates` maps to ArchiMate aggregation: this element gathers elements on the list, while those elements may also belong to other elements.
- `assigned` maps to ArchiMate assignment: elements on the list are assigned to this element.
- `realizes` maps to ArchiMate realization: this element realizes elements on the list, such as requirements.
- `consumes` maps to ArchiMate serving: this element uses services provided by elements on the list.
- `accesses` maps to ArchiMate access: this element accesses objects on the list.
- `depends` maps to ArchiMate influence: this element depends on elements on the list.
- `associated` maps to ArchiMate association: this element is associated with elements on the list.
- `triggered` maps to ArchiMate triggering: this element is triggered by components on the list.
- `flows` maps to ArchiMate flow: this element gets data from or comes next in sequence after elements on the list.
- `specializes` maps to ArchiMate specialization: this element specializes elements on the list.

This convention makes the direction in the DSL explicit and keeps the storing element loosely coupled: a consumer can declare the services it consumes, a dependent element can declare what it depends on, and a triggered element can declare what triggers it without the source element maintaining lists of all targets. The relationship definitions retain their ArchiMate meanings when their direction is interpreted by tools or visualizations.

Element keywords use plural names; relationship and connector keywords use singular names. Their values are arrays. The `and` and `or` connectors represent the two ArchiMate Junction variants.

## Model structure and grammar rules

### Elements and attributes

- Every element has five basic attributes: `namespace`, `name`, `displayName`, `description`, and `level`. Only `name` is required; the other attributes are optional.
- Namespace segments are separated by `/`. An element inherits its namespace from its containing element when it does not specify one itself. A locally specified namespace is appended to the inherited namespace, and the resulting namespace is inherited by the element's children.
- The character rules for `name` follow Java identifiers; `/` is not allowed in a name.
- Elements are defined in arrays under their element-type keywords. The array keyword identifies the element type and is part of an element's identity.

### Identity and names

- An element is identified by the complete `/`-separated path: its effective namespace segments, followed by the element-type array keyword and `name` for each element from the model root to that element. The complete path is the identifier; it is not necessary to distinguish which segments came from the namespace and which came from nesting.
- Names must be unique among all children of the same parent, across all element-type arrays, even though the array keyword is part of the identity path.

### Nesting and implicit relationships

- Any element type may be nested under any other element type. Nesting an element creates an implicit relationship between the containing element and the nested element.
- The default relationship for a pair of containing and nested element types is determined by a relationship table. Because every type may contain every other type, the table conceptually covers the Cartesian product of element types. The representation of this mapping (for example, a generic rule or an expanded table) remains to be chosen.

### Explicit relationships and references

- Relationship tables contain references only, not inline element definitions. A reference is needed to resolve the referenced object's element type.
- A list entry can use `ref` with a string containing the referenced element's path. The path identifies the element and therefore also determines its type.
- An absolute reference path starts with `/` and is resolved from the model root. A relative reference path starts with `./` or `../`; `.` denotes the current element and each `..` moves to its parent element. The element used as the starting point for resolving a relative reference remains to be defined.

### Points to resolve

- The default-relationship table's row and column structure, and whether it stores every type pair or uses a generic rule, still need to be specified.

## Incorporating C4 model levels into the language structure

The `level` attribute represents an element's C4 abstraction level. It is separate from the element type and its nesting: nesting alone does not always increase the C4 level.

- Elements at the model root have level `0`; if specified explicitly, their `level` must be `0`. If `level` is omitted on a nested element, its effective value is determined by the parent.
- A nested element whose parent has level `0` defaults to level `0` as well. This means any number of nested elements can remain at level `0`.
- When a parent has a level greater than `0`, a nested element defaults to its parent's level plus one.
- An explicitly assigned `level` on a nested element overrides the default. It must be greater than or equal to the parent's effective level; it may equal the parent's level or be greater than the level implied by nesting.
- Setting a nested element's level to `1` activates the incrementing rule for its children: unless explicitly assigned another valid value, each child has level `2`, and the same rule applies to descendants.

## Feedback, discussions, and issues

Feedback, questions, and proposals are welcome. Anyone with a GitHub account can participate:

- Use [GitHub Discussions](https://github.com/ais-land/c4mate/discussions) for open-ended questions, language design ideas, and general feedback.
- Use [GitHub Issues](https://github.com/ais-land/c4mate/issues) to report bugs or concrete gaps in the specification by [opening a new issue](https://github.com/ais-land/c4mate/issues/new).

When opening an issue, include:

- What part of the language, grammar, or skill it relates to
- A short example or use case illustrating the problem or suggestion
- Your expected outcome or proposed change
