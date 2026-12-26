# Cod Hand

A manuscript's hand.

- `eid` (`string`): the entity ID for this hand.
- `name` (`string`): the conventional hand's name.
- `instances`\* (🧱 [`CodHandInstance[]`](cod-hand-instance.md)): the instances of this hand in the manuscript.
- `descriptions`\* (🧱 [`CodHandDescription[]`](cod-hand-description.md)): a set of descriptions for this hand. These are variously referenced by `instances`.
- `subscriptions` (🧱 [`CodHandSubscription[]`](cod-hand-subscription.md)): the hand's subscriptions.
- `references` (🧱 [`DocReference[]`](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/doc-reference.md)): the documental references.
- `ids` (🧱 [`AssertedCompositeId[]`](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/asserted-composite-id.md)): the identification(s) for this hand.
