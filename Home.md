Welcome to the anf-code-challenge-v1 wiki!

## Exercise 1

PR: https://github.com/rkganji/anf-code-challenge-v1/pull/1

After installing the code and content packages, page `/content/anf-code-challenge/us/en/user-form.html` can be used for testing the user form functionality.

* `UserServlet.java` is the starting point for the backend implementation for saving the user details
* user-form.html page mentioned above uses `/apps/anf-code-challenge/components/form/userform` component to render the form. This component uses other existing form element components. It includes a JS clientlib to post the data to servlet on submit and perform error handling.

## Exercise 2

PR: https://github.com/rkganji/anf-code-challenge-v1/pull/2

After installing the code and content packages, page `/content/anf-code-challenge/us/en/news-feed.html` can be used for testing the news feed component.

- `NewsFeedModel.java` is the sling model backing the news feed component
- News feed component is available under `/apps/anf-code-challenge/components/newsfeed`
- Test coverage report for the `NewsFeedModel.java` is committed under `src/test/resources` folder of core project

## Exercise 3

PR: https://github.com/rkganji/anf-code-challenge-v1/pull/3

- Queries are documented in `src/java/resources/Exercise3.html`
- Implementations for executing queries via QueryBuilder API and SQL2 queries are demonstrated in `ContentServiceImpl.java`

## Exercise 4

PR: https://github.com/rkganji/anf-code-challenge-v1/pull/4

- Please refer `PageCreateListener`
