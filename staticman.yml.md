[Staticman](https://staticman.net) is a comment engine for static sites that was
developed by [Eduardo Boucas](https://github.com/eduardoboucas/). Unlike Disqus
and other similar comment engine, all content is hosted directly on your site
rather than on someone else's server.

*Note:* If you need any assistance with Staticman, please don't hesitate to
contact @VincentTam on [GitHub](https://github.com/VincentTam) or [GitLab](https://gitlab.com/VincentTam).
Additionally, check [his blog](https://vincenttam.gitlab.io/) for more ways to
contact him.

<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [Adding Staticman](#adding-staticman)
	- [GitHub](#github)
	- [Gitlab](#gitlab)
	- [Farmagit](#farmagit)
- [Initiate in `config.toml`](#initiate-in-configtoml)
- [Initiate in `staticman.yml`](#initiate-in-staticmanyml)
- [Optional](#optional)
	- [reCAPTCHA](#recaptcha)
	- [Prevent Excess Branches (GitHub Only)](#prevent-excess-branches-github-only)

<!-- /TOC -->

# Adding Staticman

## GitHub

Since the official GitHub App is inaccessible at this time<sup>[1](#official)</sup>,
the theme utilizes the bot created by @VincentTam.

1. Invite [**@staticmanlab**](https://github.com/staticmanlab) as a collaborator
to your project. This can be done by going your project, then **Settings →
Manage access → invite a collaborator**, and finally searching for
the bot, **@staticmanlab**.

![Add Staticman Bot on GitHub](images/staticman/collaborator.jpg)

2. Confirm the collaborator invitation by going to: `https://staticman3.herokuapp.com/v3/connect/github/<username>/<repo-name>`.

	This should return the message "OK!"

![Confirm Staticman Bot on GitHub](images/staticman/confirmCollaborator.jpg)

Staticman has now been added to your project.

## Gitlab

Add **[@staticmanlab](https://github.com/staticmanlab)** as a developer to your
project. This can be done by going to your project, then **Settings → Members
→ Invite member**, and finally searching for the bot, **@staticmanlab**.

Staticman has now been added to your project.

*Note:* There is no need to hit `/connect` as required on GitHub.

## Farmagit

Since Farmagit is a fork of GitLab, the overall setup is the same. The only
difference is that the bot on Farmagit is **[@statimcanlab1](https://framagit.org/staticmanlab1)**.

# Initiate in `config.toml`

Complete the Staticman parameters within the [`config.toml`](config.toml#paramsstaticman).

```toml
[params.staticman]
  enabled             = false
  api                 = ""  # No Trailing Slash
  gitProvider         = "github"
  username            = ""
  repo                = ""
  branch              = ""

  [params.staticman.recaptcha]
    siteKey           = ""
    encryptedKey      = ""
```

<dl>
	<dt>enabled</dt>
	<dd>Sets whether to use Staticman for comments.</dd>
	<dt>api</dt>
	<dd>Defines link to Staticman API. Defaults to <code>staticman3.herokuapp.com</code>.</dd>
	<dt>gitProvider, username, repo, & branch</dt>
	<dd>Defines the path to post comments to.</dd>
	<dt>siteKey & encryptedKey</dt>
	<dd>Defines the keys required for reCAPTCHA to work.</dd>
</dl>

---

| API Options | Endpoint |
| --- | --- |
| <del>Official Production</del><sup>[1](#official)</sup> | <del>`https://api.staticman.net`</del><sup>[1](#official)</sup> |
| GitHub | `https://staticman3.herokuapp.com` |
| GitLab | `https://staticman3.herokuapp.com` |
| Framagit | `https://staticman-frama.herokuapp.com` |

# Initiate in `staticman.yml`

Within the `exampleSite` directory, there is a Staticman config file named
`staticman.yml`. This file should be moved to the root directory of your site
(the same location as your `config.toml`).

<dl>
	<dt>branch</dt>
	<dd>Sets which branch to commit comments to.</dd>
	<dt>moderation</dt>
	<dd>Sets whether to moderate comments through pull requests or not. Default to <code>true</code>.</dd>
	<dt>reCaptcha: enabled</dt>
	<dd>Sets whether to enable reCAPTCHA.</dd>
	<dt>reCaptcha: siteKey & encryptedKey</dt>
	<dd>Defines the keys required for reCAPTCHA to work. Please see the <a href="#recaptcha">Optional: reCAPTCHA</a> below for additional information.</dd>
</dl>

If you are working on GitLab/Framagit and you have set `moderation: false`,
depending on your `branch`, you might need to take these additional steps.

- For protected branches (e.g. `master`), go to **Settings → Repository → Protected Branches** and permit the Staticman bot to push against that branch.
- For unprotected branch (GitHub's default), there are no additional measures needed *no* measures needed.

# Optional

## reCAPTCHA

To prevent spam, please enable [reCAPTCHA](https://www.google.com/recaptcha/intro/v3.html).
As of right now, you should specifically use [reCAPTCHA v2 Checkbox](https://developers.google.com/recaptcha/docs/display).

1. Register a new site for [reCAPTCHA](https://www.google.com/recaptcha/admin/create).
2. Select **reCAPTCHA v2** then **"I'm not a robot" Checkbox**.
3. Add your `baseurl` to **Domains**. If you would like to test locally, add
`localhost`.
4. Copy your **Site Key** and paste it into both the `config.toml` and `staticman.yml`.
5. Encrypt your **Secret Key** by hitting the Staticman API at `https://{your-staticman-api}/v3/encrypt/{your-site-secret}`. An example using the default endpoint would be `https://staticman3.herokuapp.com/v3/encrypt/exampleSecretKey`.
6. Copy your newly encrypted secret key and paste it into both the `config.toml`
and `staticman.yml`.

:warning: Do **not** push your *Secret Key* to your repository as this is a
security risk. You **should** push your *Encrypted Key* from the Staticman API.
:warning:

## Prevent Excess Branches (GitHub Only)

To prevent excess branches (from comment pull requests) from piling up, please go to
your project, then **Settings → Webhooks**.

1. Set **Payload URL** to the endpoint set in your `config.toml`. The default is
`https://staticman3.herokuapp.com`.
2. Add `/v1/webook` to the end of the **Payload URL**. For example, `https://staticman3.herokuapp.com/v1/webhook`.
3. Set **Content type** to **application/json**.
4. Select **Let me select individual events.** and then select **Pull Requests**.
5. Ensure **Active** is checked.

For further reference, check the [Staticman documentation for webhooks](https://staticman.net/docs/webhooks).

*Note:* This is unnecessary with GitLab and Farmagit as there is a checkbox for
deleting the source branch next to the **Merge** button in each pull request.

---

<a id="official">1</a>: Due to [eduardoboucas/staticman#307](https://github.com/eduardoboucas/staticman/issues/307),
the official production instance, `api.staticman.net`, is inaccessible.
