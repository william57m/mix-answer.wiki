V1
- [x] Implement question table + endpoint + tests
- [x] Implement answer table + endpoint + tests
- [x] Implement vote table + endpoint + tests
- [x] Implement LDAP authentication
- [x] Implement session store with Redis
- [ ] Write missing tests for authentication handlers (`core/api/authentication.py`)
- [x] Implement tags handler
  - GET list only to be able to search for tags in the UI
- [x] Handle tags on question creation
  - POST /questions should allow to directly give a list of tags to create them
  - At least one tag should be required to categorize the question
- [ ] Enhance views feature
  - Check implementation [here](https://meta.stackexchange.com/questions/36728/how-are-the-number-of-views-in-a-question-calculated)
  - Use Redis to store the cache data
  - Increase view counter on GET /questions/id handler
- [x] Implement search feature
  - Improve GET list /questions to be able to give a search param or create a smarter dedicated endpoint for the search
- [x] Improve vote feature to be able to vote up or down
  - Currently the vote endpoint is a toggle (like/remove like associated to a answer and a user) but we'd like to be able to like or dislike to increment or decrement the counter.

V2
- [ ] Add filter/sorter to show hottest topics/questions
- [x] Add register user endpoint (V1 works with LDAP only)
- [ ] Add ability to validate a response
- [ ] Badge for users (to distinguish reliable users)
- [ ] Allow users to post comment under response
- [ ] Add a notification mechanism (simple, by email first)
  - An email should be send when someone respond, and all people involved in the conversation should receive an email
  - A user should be able to unsubscribe from a thread
- [ ] Improve to dict method + handler to be able to only returns asked property
  - For example GET /questions?param=id,title should return a list of question containing id and title only.

Ideas
- Add feature to promote question/answer to display it on a dedicated page like "More asked question" (See [here](https://support.coinbase.com/) for example)
