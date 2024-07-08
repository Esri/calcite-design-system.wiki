---
tags: [tokens]
---

# Calcite Design Tokens

Why are you reading this introduction? You're likely on this page because you are trying to solve an immediate problem. You need to [use](/tokens-getting-started), [update](/tokens-contributing#update-tokens), or [add](/tokens-contributing#add-tokens) Calcite tokens or need to understand how to [use tokens within your project](/tokens-getting-started#import). It likely feels overwhelming. You want to do this one little thing with tokens and get back to building hugely impactful apps for your geo-information system. But Design Tokens are more than a variable, they are a methodology for storing and sharing distinct design decisions in an enterprise design system.

## What are Design Tokens?

**Design tokens encapsulate essential visual elements such as colors, typography, spacing and more.** They provide a powerful solution to standardizing, documenting, and reusing shared design decisions and providing those visual interface elements as data exported for each unique supported context, also called a **platform**.

In the ever-expanding global digital ecosystem, designing and maintaining user interfaces that resonate across diverse geographical, technological, and spacial contexts is a formidable task. Design systems grapple with the ever more complex need for consistency and documentation of design patterns.

### Design tokens improve

* Communication and collaboration of shared design decisions across teams and modalities
* Management and documentation of the Calcite Design System

### Design tokens helps achieve

* Unique source of truth to improve better communication and collaboration from design to development
* Design consistency across any product UI
* Improved management of the design system
* Easier management of themes and white-labelling features

## Naming tokens

In Calcite’s Design Token names must be unique, meaningful, easy-to understand, modular, and consistent. We have simple rules that allows the team to keep creating design tokens consistently and we provide template token sets to move work forward ensuring consistency and scalability. [Read more about the Calcite Design Tokens naming schema.](/tokens-naming-schema).

When the TokenTransformer is run, each token's unique identifier in the naming schema is parsed and converted to a variable name for the appropriate platform context. [Read more about platform output](/tokens-platforms).
Component tokens currently only exist in Calcite Components because that was the domain they were built for but will be moved to the Calcite Design Tokens package in a future update.

```mermaid
flowchart TD
    note("This is a reference to a core variable")-.->token

    subgraph one
        system('calcite') --> token
        tier('global') --> token
        type('color') --> token
        group('foreground') --> token
        scale('1') --> token
    end
    subgraph two
        token["`{calcite.core.color.neutral.blk.000}`"]
        tokenTransformer{{ Token Transformer }}
        cssToken("--calcite-color-foreground-1: #ffffff;")
        token-->tokenTransformer-- global.css -->cssToken
    end

    style system fill:#beb
    style tier fill:#bbf
    style type fill:#bff
    style group fill:#ccc
    style scale fill:#000
```

```mermaid
flowchart LR
    componentToken(COMPONENT TOKEN)
    globalToken(GLOBAL TOKEN)
    coreToken(CORE TOKEN)
    raw(RAW VALUE)
    
    componentToken --> globalToken
    globalToken --> coreToken
    coreToken --> raw

    style componentToken fill:#beb
    style globalToken fill:#bbf
    style coreToken fill:#bff
    style raw fill:#ccc
```

## Token values

When the TokenTransformer is run token values are calculated based on a token's type and the platform they are being built for. All token values for the web platform are exported as a single string value.

```mermaid
flowchart LR
    id1(CALCITE COMPONENT TOKEN)-->id2(GLOBAL TOKEN)-->id3(CORE TOKEN)-->id4(RAW VALUE)
    style id1 fill:#beb
    style id2 fill:#bbf
    style id3 fill:#bff
    style id3 fill:#ccc,stroke-dasharray: 5 5
```

### String values

Most tokens are strings. Core tier tokens are always strings representing a raw value and all other token tiers should be string references to higher tier tokens.

### Composite values

A composite token is a map of string values representing a complex token like `Shadow`.  [read more about composite tokens from the W3C Community Group](https://design-tokens.github.io/community-group/format/#composite-design-token).

## Token documentation

Global and core token documentation is generated automatically via the TokenTransformer in for the [Esri Developer Docs](https://next.sites.afd.arcgis.com/calcite-design-system/foundations/tokens/reference). Component tokens documented via JSDocs in the SCSS file for each relevant component. This is to support the existing component variables documentation process but will be moved to use the Calcite Design Tokens Transformer in the future. [Read more on the tokens documentation page.](/tokens-documentation)