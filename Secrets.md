Put secrets in `.env.local` file. For example:

```sh
# .env.local
CLIENT_ID=<YOUR CLIENT ID>
CLIENT_VERIFIER=<YOUR CLIENT VERIFIER>
CODE_CHALLENGE=<YOUR CODE CHALLENGE>
STATE=<YOUR STATE>
```

To generate the client ID, you must create a new app on Etsy. See https://www.etsy.com/developers.

To generate the client verifier, code challenge, and state values, use [`/api/code_generator`](https://github.com/airicbear/etsy-demo/blob/main/app/api/code_generator/route.ts).
For more info on these values, see https://developers.etsy.com/documentation/tutorials/quickstart#generate-the-pkce-code-challenge.