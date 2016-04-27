Debby can communicate via multiple channels. Mostly, you'll only want to setup a single one. But multiple at the same time is not a problem.

- [GitHub](#github)
- [Trello](#trello)
- [Slack](#slack)
- [Email](#email)

---

## GitHub

Debby creates an issue at your GitHub repository for each updatable package.

Getting started:

1. [Generate a personal access token](https://github.com/settings/tokens) in your GitHub settings.
2. Choose the scope `public_repo` ("Access public repositories") or `repo` ("Full control of private repositories").
3. Add an `notify_github` option:

``` json
{
	"notify_github": {
		"repository": "example/project",
		"token": "personal access token"
	}
}
```

## Trello

Debby adds a card in your Trello board for each updatable package.

Getting started:

1. [Authenticate at Trello](https://trello.com/1/authorize?name=Debby&expiration=never&scope=read,write&response_type=token&key=9b174ff1ccf5ca94f1c181bc3d802d4b) and copy the token.
2. Decide which list in your board should get the cards.
3. Open a card currently in that list (or create one temporarly), add `.json` to your browser address bar and go.
4. Look for `"idList":` and copy the id behind it.
5. Add an `notify_trello` option:

``` json
{
	"notify_trello": {
		"list": "list id",
		"token": "personal token"
	}
}
```

## Slack

Debby sends a message to a Slack channel for each updatable package.
If multiple packages are found updatable in one run, it adds a single message for all.

Getting started:

1. [Install an incoming webhook](https://slack.com/apps/A0F7XDUAZ-incoming-webhooks) on your team's channel.
2. Copy the "Webhook URL", it looks like `https://hooks.slack.com/services/T00000000/B00000000/XXXXXXXXXXXXXXXXXXXXXXXX`.
3. You don't need to adjust any other setting on the webhook.
4. Add an `notify_slack` option:

``` json
{
	"notify_slack": {
		"webhook": "https://hooks.slack.com/services/T00000000/B00000000/XXXXXXXXXXXXXXXXXXXXXXXX"
	}
}
```

## Email

Debby sends an email to your inbox with a list of currently updatable packages.

Getting started:

1. Decide on the recipient of the messages.
2. Collect login details for your SMTP server.
3. Add an `notify_email` option:

``` json
{
	"notify_email": {
		"recipient": "devops@example.com",
		"host": "smtp.example.com",
		"port": 587,
		"security": "ssl",
		"user": "devops@example.com",
		"pass": "password"
	}
}
```
