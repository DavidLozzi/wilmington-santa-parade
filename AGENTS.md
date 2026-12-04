# Wilmington Santa Parade

A website to track the location of Santa on the day of the Wilmington Santa Parade.

## details

- Runs on AWS Amplify Gen2
- Keep [DEV.md](DEV.md) up to date as needed.

## learnings

As you interact with the user and if you find anything that is out of the norm or an area where and the user went back-and-forth, or the user had to correct you, save your learnings below.

### learnings
List your learnings in bullets below

- "Authentication expired or API key is invalid" on /track = AppSync API key expired (365-day key, renews yearly around Nov 30), not a Google key. Fastest fix without the Amplify CLI: `aws appsync update-api-key --region us-east-2 --api-id jd5w6bklczezzi235yjxn4tmce --id <key id> --expires <epoch, rounded to hour, ≤365d>`. Same key id, so no frontend redeploy needed. Then update `apiKeyExpirationDate` in `amplify/backend/api/wilmingtonsantaparad/cli-inputs.json` and `amplify/backend/backend-config.json`.
