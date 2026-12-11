# Virtual Rolodex: Build Summary

## 1. Goal

A web app for about 40,000 employees. Each user flips through a vertical Rolodex of contacts, adds anyone in the organization, takes notes, and sees recommendations (for example, people who took the same course).

Priorities, in order:

1. Very little upkeep for the owning office.
2. Notes and saved contacts stay in a file the user controls, not in our database.
3. Simple code that a small team can maintain.

## 2. Architecture

| Piece | Where it lives | Access |
|---|---|---|
| Personnel data (current details for every employee) | Our data source | Read-only |
| Recommendations (keyed by employee ID) | Our data source | Read-only |
| Rolodex file (saved contact IDs and notes) | User's mapped drive | Read and write, by the user's browser |

The two data sources may be tables in one existing database. The server never receives or stores notes.

## 3. Sign-in and security

- Users sign in with the organization's identity provider.
- The server takes the employee ID from the validated sign-in token. **Never** from the request or the Rolodex file.
- Every endpoint requires sign-in and returns only fields approved for all employees to see.
- Rate limit search and detail requests to deter bulk copying of the directory.
- Escape all text from files and data sources before display. Validate the file against its schema.
- Do not send note text to logs, analytics or error reporting.

## 4. Server endpoints (all read-only)

| Endpoint | Returns |
|---|---|
| `GET /me` | Signed-in user's employee ID and name |
| `GET /recommendations?cursor=` | The user's recommendations, 50 per page (average total is about 500), with the reason for each |
| `GET /employees/search?q=` | Top 20 matches across all employees |
| `POST /employees/lookup` | Current details for a list of IDs, in batches of up to 200. POST is used only to carry the list |

Index by employee ID and by the fields used in search.

## 5. Rolodex file

File name: `rolodex-<employeeId>.json`. Suggested folder: `Rolodex` on the user's mapped drive.

```json
{
  "version": 1,
  "ownerId": "E12345",
  "contacts": {
    "E67890": { "note": "Met in the leadership course", "updated": "2026-12-10T22:41:00-05:00" }
  }
}
```

- Store only IDs, notes and timestamps. Contact details always come from the server.
- If `ownerId` does not match the signed-in user, do not open the file.
- If a saved ID is no longer in the directory, keep the note and label the card "No longer in directory".

## 6. File handling

Use the File System Access API (Chrome and Edge only). Show a clear "unsupported browser" message elsewhere.

**First visit on a browser**

1. After sign-in, offer **Open my Rolodex** (`showOpenFilePicker`) and **Create new Rolodex** (`showSaveFilePicker`).
2. Show instructions: "Choose your mapped drive, then the Rolodex folder."
3. For new files, pass `suggestedName`, `id: "rolodex"` and `startIn: "documents"`.
4. A website cannot set a path such as `H:\` or create the file without the user choosing it.
5. Store the file handle in IndexedDB, keyed by employee ID.

**Return visits**

1. Load the handle and call `queryPermission({ mode: "readwrite" })`.
2. If not granted, show a **Reconnect my Rolodex** button that calls `requestPermission` (needs a click).
3. Tell users to choose **Allow on every visit**.
4. If the handle is missing or the file cannot be read, return to the first-visit screen.

**Saving**

- Autosave about 1 second after the user stops typing, and immediately on add or remove.
- One write at a time, in order. Writes happen through `createWritable()` and take effect on `close()`.
- Before writing, check whether the file changed since it was last read (another tab or computer). If so, do not overwrite; merge by contact using the newest timestamp, and keep both notes if unsure. Record removals so a merge does not restore them.
- Never replace an existing file with an empty one.
- Show status: Saving, Saved, or Not saved. Show "Saved" only after `close()` succeeds.
- If saving fails, keep changes in memory, warn before the page closes, and offer a download.
- On sign-out, clear notes from memory. Do not cache note text in browser storage.

## 7. User interface

- Vertical Rolodex with a 3D flip to the next or previous card.
- Controls: mouse wheel, swipe, arrow keys and on-screen buttons.
- Card shows contact details and the note box.
- Search and add anyone, with or without a shared course.
- Recommendations panel with **Add** buttons and the reason for each.
- Respect reduced-motion settings and support screen readers and keyboard use.
- Render only the cards near the current one, since a Rolodex could be very large.

## 8. Build order

1. Prototype with fake data: file create, open, reconnect and autosave.
2. **Test on real shared computers before building further** (section 9).
3. Rolodex interface.
4. Server endpoints and sign-in.
5. Pilot with a few dozen people who often switch computers.
6. Load test for the expected number of simultaneous users.

## 9. Test first

- Can the picker open, create and save a file on the mapped drive?
- Do browser policies allow the File System Access API?
- Do shared computers wipe browser profiles at logoff? If so, users must select the file at every login.
- Does "Allow on every visit" persist after a browser restart?
- Does the Documents folder point to the mapped drive? If so, `startIn: "documents"` opens in the right place.

## 10. Open questions

- Which database holds the data, and which identity provider is used?
- Which claim in the sign-in token maps to employee ID?
- Is the user drive a network drive or OneDrive? With OneDrive, consider saving to an app folder through Microsoft Graph instead, which avoids the file picker (confirm work-account permission support).
- Which contact fields may be shown?
- Do records or privacy rules apply to notes stored on organization drives?

## 11. Out of scope for version 1

Server-side notes, sharing notes, file attachments, mobile support and offline use.

## Instructions for the coding assistant

Start with step 1 of the build order. Ask about open questions that block the current step, and do not invent the database schema or sign-in details. Check current browser documentation for the File System Access API.
