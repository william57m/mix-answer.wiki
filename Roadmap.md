V1
- [x] Basic features (Question, Answer, Vote)
- [x] Implement session store with Redis
- [ ] Write missing tests for authentication handlers (`core/api/authentication.py`)
- [ ] Implement tags handler
  - GET list only to be able to search for tags in the UI
- [ ] Handle tags on question creation
  - POST /questions should allow to directly give a list of tags to create them
- [ ] Add views feature
  - Check implementation [here](https://meta.stackexchange.com/questions/36728/how-are-the-number-of-views-in-a-question-calculated)

V2
- [ ] Add register user endpoint (V1 works with LDAP only)
- [ ] Add ability to validate a response
- [ ] Badge for users (to distinguish reliable users)
- [ ] Allow users to post comment under response