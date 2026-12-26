# ATLAS 27 · How the comparison desk works

Open [index.html](index.html) in a browser. Save an option, add it to Compare and adjust a priority. Those three actions cover the main architecture of the admissions desk. This project and the global data observatory have separate datasets and codebases.

## Finding your way through one large file

The page keeps its research, styles and JavaScript together. In an editor, use Find on the function names below. Folding long data lines makes the rest much easier to read.

| Search for | What you will find |
| --- | --- |
| [DATA and DEFAULT](index.html#L12-L14) | The published dossiers and the starting state for one reader. Saved browser values are combined with the defaults. |
| [save](index.html#L18) | Serialize changes to the browser key `atlas27-v2`. The research data remains separate from personal choices. |
| [navigate and render](index.html#L24-L25) | Select a page and rebuild its display using the active theme, language and state. |
| [catalog and filterCards](index.html#L31-L33) | Build the visible set of cards from the dossiers and filter controls. |
| [toggleSave and toggleCompare](index.html#L34-L35) | Add or remove stable IDs. The comparison list has a four-option limit. |
| [score](index.html#L30) and [updateRanks](index.html#L43) | Choose the weights for the region, calculate scores and sort copies of the two lists. |
| [calculate](index.html#L45) | Read and constrain cost inputs, then build supported, partial-support and stress scenarios. |
| [exportState and importState](index.html#L91-L92) | Move selected personal state using a versioned JSON file. Check the format, IDs and weight ranges. |
| [lookupEvidence](index.html#L228) and [sendAIMessage](index.html#L236) | Search the bundled evidence locally or use the separate chat route on a configured host. |

## Read the score without the interface

Here is a short, equivalent version of the arithmetic in `score`. The five ratings are editorial judgements. The weights express what matters to the reader.

```js
function weightedScore(ratings, weights) {
  const total = weights.reduce((sum, weight) => sum + weight, 0)
  if (total === 0) return null
  const points = ratings.reduce((sum, rating, i) => sum + rating * weights[i], 0)
  return Math.round(points / total * 20)
}
```

For a fictional option with ratings `[5, 3, 4, 2, 1]` and weights `[2, 1, 1, 0, 0]`, the sum is 17 and the total weight is 4. The desk displays **85**. All weights at zero return `null` because the calculation has no denominator. This score records a preference. It cannot predict admission.

## Follow saved data across a reload

```mermaid
flowchart TD
  A[Read defaults and stored choices] --> B[Render cards]
  B --> C[Select a comparison]
  C --> D{Already selected?}
  D -->|Yes| E[Remove its ID]
  D -->|No| F{Room for another?}
  F -->|Yes| G[Append its ID]
  F -->|No| H[Explain the four option limit]
  G --> I[Save browser state]
  E --> I
```

The storage key `atlas27-v2` and exported file marker `atlas27-v1` serve different purposes. An export describes the backup format. Changing the storage key alone can leave returning readers with an empty desk.

## Check a change

Use a clean browser profile and fictional inputs. Select four dossiers, try a fifth, remove one, then add another. Reload and compare the IDs. Export a backup, import it in a separate test profile and verify the same shortlist. For a new dossier, give it a unique ID, five ratings and dated sources. For a new state field, update defaults, save and import together.

The static build can search its embedded evidence offline. The separate `/api/chat` endpoint requires a server. Deadlines and costs belong to the published research snapshot and need fresh source checks before use.
