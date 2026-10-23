---
tags: [tokens]
---

# Contributing

If you want to create and use tokens with Calcite Components, start in [Getting Started](Tokens-Getting-Started#using-tokens-in-calcite-components). If you want to work on core or semantic tokens, read [Semantic Tokens](Semantic-Tokens).

General questions to ask when considering contributions to Calcite Design Tokens

1. Has the context been reviewed by design?
1. Are there similar existing visual patterns?
1. What visual pattern are you trying to describe?
1. Why don't existing tokens meet the use-case?
1. Which tier should the token be applied to?

## Breaking changes

Renaming or removing a **public, supported design token** is a breaking change and must be tagged as such. A public token's name remains part of its API even if it is unused internally. Internal variables and unintentionally exposed, undocumented implementation details are not automatically supported public tokens; confirm their intended exposure and downstream use with the Calcite team before classifying a change.

Any questions about the tokens schema should be brought up to the Calcite team. Core token value changes are always breaking changes due to the scale of their effect on downstream applications. If possible, changes to these tokens should be communicated at least 1.5 breaking-change cycles before the update. To meet deadlines, new tokens can be namespaced under a team domain and used alongside Calcite.

Document planned token replacements and removals according to [Deprecation Guidance](Deprecation-Guidance). Component-token metadata uses `@deprecated`; core and semantic token sources record the notice in `$description`. Include the deprecation version, removal target, and replacement where available, and coordinate the communication and support window with the team.

## Contributing checklist

1. Does the [token name describe a unique design decision](Tokens-Introduction#naming-tokens)?
1. Token name is approved by the Calcite team
1. [Core and semantic token outputs are rebuilt](Tokens-Build#building-token-outputs)
1. [Token(s) are tested](tokens-testing)
1. [Token(s) are documented](tokens-documentation)
