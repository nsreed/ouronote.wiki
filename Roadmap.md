## About

_This is mostly a list of features and enhancements we hope to implement before launch._

See also [Technical Roadmap](./Technical-Roadmap) for non visible enhancements and technical features.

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

## Alpha - Hard Launch Priorities

_Once these are done, we are useable enough to be publicly shared out on a demo service._

- [ ] Easy PNG export
- [ ] SVG Text support
- [ ] Background image (for tracing)
  - [ ] User wanted to drag an image in to drop it on the page.
- [x] Tool properties should hide non applicable options upon tool change
- [ ] User account creation
  - [ ] passwords don't match message
  - [ ] username taken message
- [ ] Selected Items
  - [ ] Selection context menu
    - [ ] Bring to front
    - [ ] Send to back
    - [ ] Copy/Paste
  - [ ] Resize selection
  - [ ] Rotate selection
  - [ ] Selected item properties (CHANGING STOKE COLOR IS PRIORITY)
    - [ ] Stroke width, color, style...
- [ ] Quick & dirty swatch (store last ~4 colors selected by color picker)
- [ ] Eyedropper - sets active style to style of selected line
- [ ] Options for variable pen stroke smoothing
- [ ] Bug Report - add system capabilities (touch, digitizer)
- [ ] What should we call/rename "vectors"? [Meme/Memes, 'Verse/Universes, Note/Notes]
- [ ] Get a URL to publish under subdomain?
  - [ ] Update OpenGraph Tags with actual URLS
- [ ] Ensure that licensing has been set up in a way that allows user creations to be licensed independently
  - [ ] Any content templates etc. have been labeled as being available for the user to use freely
  - [ ] A disclaimer upon using the 'view' feature allows for public viewing of the content with the software
  - [ ] The ability to flag shared content under a particular license


## TODOs

_Other notable todo items unrelated to the aforementioned launch_

- [ ] Make it possible to see who has edit access to a vector
- [ ] Better Color Picker widget?
- [ ] Peerless mode/peer configuration
- [ ] Encrypted documents
- [ ] Device based anonymous "logins" for quickly starting to draw. Associating it with a login after the fact.
- [ ] Golf
- [ ] Tests
- [ ] Get production builds functional, specifically to enable minification & caching/cache-busting on live copies.
- [ ] Implement basic offline website features (["Progressive Web App"](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps)).
  - [ ] Possibly a full PhoneGap/Cordova (or react native rewrite) for mobile/desktop
- [ ] Non-chromium browser support
- [ ] Implement toggle-able dev/prod feature flags to more easily show useful debugging panels.
- [ ] Create random name/title generator to help users not have "untitled" new vectors.

## Running list of Known Bugs

- [ ] Odd random occurrence of creating a new vector not showing as editable (no toolbar) when redirected to it, but works on page refresh
- [ ] Fullscreen on mobile shouldn't trigger address bar
- [ ] Import is broken
- [ ] Log out action should not load login screen before refresh (possibly navigate to home page or custom 'logging out...' page)
- [ ] Pen stroke color can sometimes apply itself to previous paths (these paths might not sync to GUN (or aren't syncing their classNames))
- [ ] Bug report is blowing up due to too many lines. `tail(100)`
- [ ] Sync silently fails when peer isn't connected
  - [ ] Local system settings deserialization causes bad state (ape's disconnecting peer + not able to make new vector)
- [ ] Add to favorites/Request/Accept "resets" workspace (i.e., selected tool)

## UX Testing Notes

_The following are observations made during UX testing_

Login

- [ ] user creation is hanging/softlocking

View

- [ ] Need on-screen message explaining that user must log in
- [ ] After clicking edit, progress bar should come with "redirecting" message and/or fade the screen
- [ ] Move info link and/or change color to draw less attention

Editor

- [ ] Clear selection when changing to a drawing tool
- [ ] Right-click is triggering pen tool
- [ ] Right-click > Save Image should have a background color
- [ ] Give ability to share either an edit or view link
- [ ] Needs tooltip/callout when new edit requests arrive
- [ ] "undo" is confusing, since it only applies to lines - maybe clear the undo stack when performing an un-undoable action
- [ ] Needs more obvious "back" button - maybe different icon
- [ ] Greedy Select property for rectangle select
- [ ] Create a single select tool where "mode" property can switch between lasso and rectangle
- [ ] Updates to tool properties is hard to notice (needs more space and/or animation)
- [ ] Pan and Move icons might be ambiguous?

Invite Requests

- [ ] Make accept/deny buttons more prominent (FABs?)
- [ ] Limit list and/or window width to prevent aliases from being too far away from buttons

Download

- [ ] Should have choice between PNG, SVG, or paper JSON
- [ ] PNG should have background color option

System Settings

- [ ] Needs a "back" button

Confirmation Dialog

- [x] "yes" should be the leftmost option
- [ ] "no" can still be default

Peer Statistics

- [ ] Possibly disable via feature flag
- [ ] Needs explanation for what the window does
