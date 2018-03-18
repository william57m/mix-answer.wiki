V1
- [x] Implement question table + endpoint + tests ([@william57m](https://github.com/william57m/))
- [x] Implement answer table + endpoint + tests ([@william57m](https://github.com/william57m/))
- [x] Implement vote table + endpoint + tests ([@william57m](https://github.com/william57m/))
- [x] Implement LDAP authentication ([@william57m](https://github.com/william57m/))
- [x] Implement session store with Redis ([@william57m](https://github.com/william57m/))
- [ ] Write missing tests for authentication handlers (`core/api/authentication.py`)
- [x] Implement tags handler ([@william57m](https://github.com/william57m/))
  - GET list only to be able to search for tags in the UI
- [x] Handle tags on question creation ([@william57m](https://github.com/william57m/))
  - POST /questions should allow to directly give a list of tags to create them
  - At least one tag should be required to categorize the question
- [ ] [UI] When creating a question we should force the user to put at least one tag (to categorize the question)
- [ ] Add views feature
  - Check implementation [here](https://meta.stackexchange.com/questions/36728/how-are-the-number-of-views-in-a-question-calculated)
  - Use Redis to store the cache data?
  - UI to call an endpoint explicitly or trigger that automatically when open a question on the GET /questions/id?
- [ ] Implement search feature
  - Improve GET list /questions to be able to give a search param or create a smarter dedicated endpoint for the search
- [ ] Improve vote feature to be able to like/dislike
  - Currently the vote endpoint is a toggle (like/remove like associated to a answer and a user) but we'd like to be able to like or dislike to increment or decrement the counter.
- [ ] Improve to dict method + handler to be able to only returns asked property
  - For example GET /questions?param=id,title should return a list of question containing id and title only.
- [ ] [UI] Make the design with ability to skin it easily

V2
- [ ] Add filter/sorter to show hottest topics/questions
- [ ] Add register user endpoint (V1 works with LDAP only)
- [ ] Add ability to validate a response
- [ ] Badge for users (to distinguish reliable users)
- [ ] Allow users to post comment under response

Ideas
- Add feature to promote question/answer to display it on a dedicated page like "More asked question" (See [here](https://support.coinbase.com/) for example)
