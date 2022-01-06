## Early Alpha - Soft Launch Priorities

_Once these are done, we are at a good enough state to have limited share-able access to testers._

- [x] Undo (either a big ol' button or part of screen - double-tap in lower-left of screen to undo)
  - [ ] Implement atomic state "snapshots" in vector-tool code, append new states to static stack, work from top of stack to retrieve previous states?
- [x] Selection tool betterment
  - [x] Lasso select
  - [x] Selection intersect mode uhhh for not needing to select whole paths with bounding box?
  - [x] Add mode for selecting whole path vs. intersect
- [x] Notify user if using unsupported browser
- [x] Rename vectors
- [x] Navigate to vector after creation
- [x] Requesting edit access should favorite a vector
- [x] View public vector without logging in (perhaps make alternate route/auth guard)
- [x] Landing page should be not just a "log in" button (maybe just use about dialog)
- [x] Indicate whether user can edit a loaded vector
  - [x] Disable pen tool when user can't edit
  - [?] Display when in a bad login state
- [x] Verify new user onboarding workflow
  - [ ] Is @ultimape's mom able to use it?