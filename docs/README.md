# Web workspace

[Delivery plan](milestones.md) · [System design](https://github.com/pixsift/pixsift/tree/main/docs)

A reviewer searches for dark, low-contrast images, excludes an intentional silhouette and previews normalization. The browser presents the measured evidence. The platform decides which records match and runs the recipe.

## Component view

```mermaid
flowchart TD
 W[Review workspace] --> E[Explorer and inspector]
 W --> P[Preview and comparison]
 W --> J[Jobs and exports]
 E --> A[Typed client interface]
 P --> A
 J --> A
 A --> M[Mock adapter]
 A --> L[HTTP and SSE adapter]
 M --> F[Local fixtures]
 L --> S[Pixsift API]
 L --> O[Signed object URLs]
```

| Planned area | Owns | Boundary |
|---|---|---|
| src/features | Upload, explorer, inspector, recipe, jobs and export views | Use client methods and view state only |
| src/client | Typed operations, pagination, event recovery and error mapping | Keep transport details out of components |
| src/mocks | Deterministic fixtures, delays and failure scenarios | Simulate responses without implementing image algorithms |
| contracts | Pinned schema snapshot, fixture provenance and generated types | Update through reviewed contract upgrades |
| tests | Browser flows, adapter checks and keyboard navigation | Mock suite runs without services |

## Review workflow

| Surface | Interaction | Failure or edge case |
|---|---|---|
| Import | Show uploaded, analyzed and unreadable counts separately. Display ready rows during analysis | Retry failed uploads independently. Explain that files go to the server |
| Explorer | Virtualize thumbnails, combine filters, page by cursor and select all matching rows | Clear selection on filter change. On stale revision show updated count and require confirmation |
| Inspector | Display source, histogram and measured reason for each tag | A low sharpness score alone never excludes an image |
| Recipe | Edit crop, fit resize, grayscale, normalization, Gaussian and separate Canny output | Label reduced previews. Discard stale responses and display field errors |
| Jobs | Show succeeded, failed, cancelled and remaining counts | Reconnect from the authoritative snapshot. A cancel request is pending until confirmed |
| Results | Compare saved copies with shared histogram axes. Offer CSV alone or selected files | Preserve completed results after partial failure. Explain missing copies |

## Selection and preview sequence

```mermaid
sequenceDiagram
 actor R as Reviewer
 participant UI as Workspace
 participant C as Client adapter
 R->>UI: Select all matches except one
 UI->>C: Freeze filter, revision and exclusions
 alt Catalog changed
 C-->>UI: 409 stale revision
 UI-->>R: Refresh count and request confirmation
 else Selection frozen
 C-->>UI: Selection ID and count
 R->>UI: Preview one source version
 UI->>C: Request preview with recipe
 C-->>UI: Job ID
 C-->>UI: Progress and result
 UI-->>R: Show only the latest recipe result
 end
```

## Contract handoff

Use the [v1 design](https://github.com/pixsift/pixsift/blob/main/docs/contracts.md) for initial examples. Until a release asset exists, label local fixtures provisional and record the source commit. Once available, pin the schema and fixtures from the same release. Verify both adapters against the same scenarios. Never fetch the latest backend branch during normal frontend builds.

The mock adapter must support a gray image with mean 42 and deviation 0, no matches, a corrupt upload, stale selection, an invalid kernel, cancellation, partial completion and duplicate progress events. Deduplicate by job ID and event ID. Keep transport switches in configuration. Never embed storage credentials.

## Delivery boundary

Run type checks, mock browser tests and a production build in web CI. Publish a versioned static build or web image. Record the compatible API version. The deployment owner pins the web artifact and tests it against real storage. A web release must not require a sibling source checkout.
