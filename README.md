# yoga-app

Planning pages for the yoga class-planning app, synced to Figma as code layers.

| Folder | Figma page | Branch Figma imports from |
| --- | --- | --- |
| `figma/key-answers` | 01 Key answers | `figma/key-answers` |
| `figma/illustration-board` | 02 Illustration board | `figma/illustration-board` |
| `figma/flows-screens` | 03 Flows and screens | `figma/flows-screens` |

`main` holds all pages. Each `figma/*` branch holds one page at its root (`index.html`), because a Figma code layer imports a whole branch. To update a page, change it on `main`, copy it to the root of its branch, push, then re-sync the code layer from GitHub.
