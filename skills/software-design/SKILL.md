---
name: software-design
description: "Use when designing a greenfield software project or deciding whether a new feature strengthens or harms the existing system."
---

# Software Design

Durable systems win by reinforcement, not accumulation. Each new feature must strengthen the features already present. That is the general concept to internalize. The properties and mechanisms below are examples of it, not the complete list.

## The Five Properties

The properties spell CODE+I.

- **Composability:** parts combine to create new capabilities.
- **Orthogonality:** a change in one area has no unexpected effects in another.
- **Discoverability:** users find and understand capabilities naturally, by building on what they already know.
- **Extensibility:** the system grows without breaking its foundation.
- **Interoperability:** elements operate WITH each other through declared contracts — a click navigates with context, a metric links to its source, an event reaches its subscribers — so nothing stands alone; the app reads as one system, not adjacent widgets.

No single property is enough. Combined, they create synergy. The system becomes more than the sum of its parts. Spreadsheets have shipped since VisiCalc in 1979 and combine all five:

- **Composability:** formulas return values that other cells and formulas consume. Simple operations compose into complex models.
- **Orthogonality:** changing a cell's formatting does not change its value. Editing a formula does not change how the sheet displays.
- **Discoverability:** the whole model is visible and directly manipulable. Users inspect formulas and trace dependencies as they explore.
- **Extensibility:** custom functions, macros, plugins, scripts, and external data connections extend the sheet without changing the core model.
- **Interoperability:** a formula's result cell is reachable by name from any other sheet; every consumer can trace to every producer through the same addressing contract.

## Mechanisms

Properties describe what a durable system looks like. Mechanisms describe how the properties emerge. Some of the most important ones. There are more.

- **Closure:** can outputs become valid inputs for further operations? Example chain: input → output → input → output.
- **Primitives:** are capabilities exposed as small building blocks? Example: `lookup`, `aggregate`, `filter` rather than `financial report builder`.
- **Uniform representation:** is information represented the same way everywhere? Example: every spreadsheet value lives in a cell, every Unix resource is a file.
- **Pure methods:** do components depend only on their inputs rather than mutating shared state? Example: `calculateTotal(items)` returns a value rather than updating a global cart.
- **Polymorphism:** do components operate on abstractions rather than concrete implementations? Example: `draw(shape)` rather than `draw(rectangle)`, `draw(circle)`.
- **Encapsulation:** can components change internally without affecting their users? Example: changing a database implementation without changing the API.
- **Direct manipulation (HCI):** do users interact with the underlying model directly and see results immediately? Example: selecting, dragging, editing, and inspecting the objects themselves.
- **Extension points:** does the system provide stable places to add behavior without modifying existing functionality? Example: plugins, hooks, events, and scripting.
- **Contracts:** do elements interact through declared interfaces rather than bespoke wiring? Example: every badge opens the same disclosure and navigates with context; every metric links to its source series; every event publishes to a subscribed bell.
- **Dimensional coherence:** do equivalent elements share identical dimensions (every row one height, equivalent columns one width), and do non-equivalent elements draw from ONE scale system (one type scale, one spacing scale, fixed height steps) so the whole reads as a single visual system? Nothing off-scale.
- **State ownership:** does each component define ALL its states internally — loading, empty, hover, focus, disabled — so consumers never build parallel markup for a state? A component changed in one state cannot drift from its others, because the states live inside it.
- **Hierarchy of attention:** does every view bring forward what matters and move what is secondary to the background? Primary content sits forward (size, position, contrast); secondary content — provenance, legal, meta — is layered back (small, muted, collapsed, linked). Nothing secondary competes with the primary center.
- **Familiarity:** can users predict what an element does before using it, from the conventions of their platform, domain and the products they already use? Example: underlined text navigates, Esc closes a dialog, Cmd/Ctrl+Z undoes. Name the convention each interaction follows. Depart from it only with evidence that users do better.

| Property | Enabling mechanisms |
| --- | --- |
| Composability | closure, primitives, uniform representation, polymorphism |
| Orthogonality | pure methods, encapsulation, polymorphism |
| Discoverability | direct manipulation, primitives, dimensional coherence, state ownership, hierarchy of attention, familiarity |
| Extensibility | extension points, polymorphism |
| Interoperability | contracts, uniform representation, extension points |

- **Congruency:** do elements that do the same job look and behave the same everywhere, with the same dimensions, states, interactions and formatting? Congruency is what uniform representation and dimensional coherence look like to the user. Two variants of one job is a defect, not a style choice.
  If our app does something differently from what users know elsewhere, switch to the common way. Change it everywhere in the app, not only in the new feature.

## Enforcement

Properties stated in prose decay. Each PR extends whichever copy it finds first, and a reviewer who agrees with the author misses the drift. Coherence holds only when the system itself rejects divergence. These are examples of that concept; there are more.

- **Consolidate before extending:** each primitive has one canonical owner. Before building on a capability, find every variant of it. Merge them into the owner and delete the rest. Deleting duplicates is part of "done", not a cleanup for later. A feature built on one of several copies deepens the split.
- **Divergence fails the build:** turn every invariant you can into a machine check: lint rules, types, tests, snapshot galleries. A rule that only a reviewer enforces is a wish. When a defect class appears, the fix includes the check that makes it impossible to reintroduce.
- **Derive, don't draw:** every secondary representation (loading, empty, error, print, export, documentation, preview) is derived from the same source as the primary, so it cannot drift. Never author a second copy that must be kept in sync by hand. Settle the shape before rendering through one shared contract, so consumers never guess.
- **Features as compositions:** specify a feature by the primitives it composes and the contracts it adds. A new primitive needs proof that no existing one can be extended. If the spec reads as a new widget, the design isn't done.
- **One computation per quantity:** each derived value (a total, ratio, growth rate, flag) has exactly one owner. Every surface (screen, chart, export, alert, report) renders that owner's output and never recomputes it. Two computations of the same quantity always diverge eventually, and the user sees the contradiction. Enforce it with architecture rules plus cross-surface equality tests.
- **Round trips:** every output a user can take away is a valid input back. What leaves the system in one form comes back in the same form without loss.
- **Independent verification:** the builder never judges their own work. Use a fresh reviewer who sees the code, not the builder's conclusion.
- **Adversarial evidence:** verify on real data and on the hard cases: missing data, a different entity type, an unknown identifier, slow responses, a re-render. Measure directly instead of trusting a proxy metric that can understate the problem. A pass on easy inputs proves nothing.
- **Observe the live system first:** audit what actually ships, not the code or the plan, before designing. Show proposals as the real before next to the proposed after, with the same data at the same scale.

## Compounding Systems

Features are not assets by themselves. They become assets only when they strengthen the capabilities already present. Durable products grow by increasing the meaningful interactions between features, not by accumulating features. The most enduring systems look surprisingly small. Their power comes from reinforcement, not addition.

The same law governs fixes: a fix's real value is the recurrence it prevents. A fix that prevents a whole class of failure pays compound interest; a one-off patch is debt. Before fixing, ask: what does this make cheaper or impossible forever? That is the dividend. Build the system, not patches.

- **Power users:** macros and shortcuts accelerate experts without adding features beginners must learn. One set of primitives serves both.

### Centers and Living Structure

Christopher Alexander formulated this in his 1996 talk [*Patterns in Architecture*](https://www.youtube.com/watch?v=98LdFA-_zfA) at ACM OOPSLA.

A **center** gains strength only through mutual reinforcement with other centers. Each center makes the others more coherent, as spreadsheet cells and formulas do. The CODE+I properties let each new feature intensify the centers already present. A feature is only as durable as the centers it intensifies.

Applied to software:

> Observe reality. Then make the smallest change that strengthens the current whole.
>
> Not: "What's the next feature?"
>
> But: "What did reality reveal? What is the smallest strengthening transformation?"

### Reflexivity

Reflexivity is built into the recursion of centers. Each structure-preserving step feeds the intensified whole back into observation. The system and its maker keep disclosing new weak centers from within. Living software regenerates its coherence through that closed loop of sensing and minimal transformation.

George Soros built his investment philosophy on the same principle in [*The Alchemy of Finance*](https://en.wikipedia.org/wiki/The_Alchemy_of_Finance). He argued that participants' biased perceptions shape the situation they are perceiving, which in turn reshapes those perceptions.

### Homoiconicity

Homoiconicity makes the program a field of centers. Douglas Hofstadter coined the term in [*Gödel, Escher, Bach*](https://en.wikipedia.org/wiki/G%C3%B6del,_Escher,_Bach) for languages like Lisp, where code and data share one representation. Such a system observes its own structure and applies the same minimal, structure-preserving transformations to itself. Reflexivity becomes operational. The software regenerates its coherence from within. Every extension becomes living structure, not bolted-on matter.
