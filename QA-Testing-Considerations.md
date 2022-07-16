# QA Testing Considerations

Since gun gives us slightly different events depending on how a user logs in, it's necessary to check critical application paths for each type of login.

Log-In Method:
- Recalled Session
- Log In
- Create User

Documents:
- Create
- Update License
- Update Title
- Editor
  - Request Edit Access
    - Get Access
    - Get Revoked
  - Grant Edit Access
  - Deny Edit Access