# HomeCare Kenya prototype

A responsive, clickable care-team prototype using fictional data. This is a product demonstration only; it is not a production clinical system and must not be used to make care decisions or store real patient information.

## Preview

Requires Node.js 18 or newer. From this folder run:

```bash
npm start
```

Or run `node server.js` if npm is not available.

Then open [http://127.0.0.1:4173](http://127.0.0.1:4173). No dependencies or account setup are required. You can also open `index.html` directly in a browser.

## Try the demo

- Search the assigned caseload by patient name or HomeCare ID and open a dossier.
- See a primary practitioner and backup in each client’s care circle.
- Review and edit a shared care plan with the client’s goal, strengths, preferences, and family or community support.
- Add one visit report with goal progress, a care-plan check, and follow-up. It is submitted once to the supervisor; an authorised family update is prepared only after review.
- Switch to the supervisor demo role to review the clinical note, agree next steps, approve it, or return it for edit.
- Turn dossier modules on or off, then open their sample sections.
- Simulate offline mode to see queued sync status. Prototype state is stored in this browser's local storage; use **Reset demo data** in the sidebar to restore the original sample state.

Everything is simulated in the browser. Role switching and authorisation labels demonstrate the intended experience and are not security controls.
## Hosted demo

The live prototype is published at https://haisenberghe.github.io/homecare.ke/.

