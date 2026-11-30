# Spec: Watch Collection

## Goal
AI Watchbox helps collectors build and manage a database of their watch collections. Collections are presented in virtual watch boxes that resemble physical watch boxes. Users control visibility at the individual watch or group level, and other users can view watches that have been shared with them.

The application maintains a central catalog of watches produced by major manufacturers and larger micro-brands, independent of any user's collection. Users can search the catalog and add a watch to their collection without manually entering detailed specifications.

AI Watchbox also estimates current market value, provides links to recent comparable sales on marketplaces such as eBay, Mercari, Vinted, Whatnot, and Poshmark, and supports selling. Users may set a "make me sell" price to indicate a watch could be sold at the right price, or list a watch for sale and cross-post it to selected external marketplaces and within AI Watchbox.

## Users
TODO: List the people who use this feature.

## Scope
- Photo-based add for one watch.
- Photo-based add for a physical watch box containing multiple watches.
- TODO: List remaining included scope.

## Non-goals
TODO: List what is out of scope.

## Requirements
- FR-001: When a user provides a photo of one watch, the system shall propose catalog matches and let the user confirm the execution before adding the watch to the collection.
- FR-002: When a user provides a photo of a physical watch box, the system shall detect watch positions, propose a catalog match for each slot, and let the user confirm or correct each slot before saving the virtual box.
- FR-003: When a confirmed catalog match is added, the system shall fill the watch record with catalog details so the user does not need to enter them manually.
- FR-004: When photo matching is uncertain or a watch is not in the catalog, the system shall offer manual search or manual entry as a fallback.

## Acceptance criteria
- Given a photo of one watch, when the user confirms a proposed execution, then the watch is added to the collection with catalog details filled in.
- Given a photo of a physical watch box, when the user reviews detected slots, then confirmed watches are added to a virtual box in the corresponding positions.
- Given an ambiguous or missing match, when the user chooses manual search or manual entry, then the user can complete the add without relying on the photo match.

## Edge cases
- Poor lighting, glare, partial occlusion, or angled photos.
- Similar executions that differ by dial, bezel, crystal, or reference.
- Duplicate detections for the same physical watch.
- Empty slots or non-watch objects in a watch box photo.
- Watches from manufacturers or micro-brands not yet in the central catalog.

## Open questions
- [NEEDS CLARIFICATION] What confidence threshold is required before a match can be auto-selected?
- [NEEDS CLARIFICATION] Should any match ever be added without user confirmation?
- [NEEDS CLARIFICATION] Which physical watch box layouts are supported at launch?
- [NEEDS CLARIFICATION] How long are uploaded photos retained, and are they used to improve matching?
