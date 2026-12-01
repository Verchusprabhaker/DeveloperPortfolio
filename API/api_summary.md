# API Summary

## What is a REST API?

A REST API is a way for one program to ask another program for data over the internet using normal web addresses (URLs). The client sends a request such as GET, and the server sends back the data, usually in JSON format. In this lab I used it to fetch my GitHub profile and a list of sample posts without opening any website.

## HTTP Status Codes Observed

- **200 (OK):** the request worked and the server sent back the data I asked for, for example my GitHub profile.
- **404 (Not Found):** the server is working, but the page or resource I asked for does not exist, for example a wrong username or a wrong URL.

## API Calls Used

- `fetch_profile.py` fetches my profile from `https://api.github.com/users/Verchusprabhaker` and saves it as `github_profile.json`.
- `https://jsonplaceholder.typicode.com/posts` returns a list of sample posts, saved as `sample_posts.json`. Running `jq length` on it gives the number of posts (100).

## jq Filter Used

```
cat API/github_profile.json | jq '{name:.name, repos:.public_repos, followers:.followers, joined:.created_at}'
```

- `jq` is the command-line tool that reads and filters JSON.
- `{ ... }` builds a new, smaller JSON object from the larger response.
- `name:.name` creates a key called `name` and fills it with the `name` field from the input.
- `repos:.public_repos` creates a key called `repos` from the `public_repos` field.
- `followers:.followers` copies the `followers` field.
- `joined:.created_at` creates a key called `joined` from the account creation date.
