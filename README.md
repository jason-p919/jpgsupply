# JPG Supply

Personal site for [Jason P. Goodman](https://jpgsupply.com/). The repo is [jason-p919/jpgsupply](https://github.com/jason-p919/jpgsupply).

jpgsupply.com is the first domain Jason registered. In 2016 it forwarded to jpgoodman.net. Both names are still his. The domain currently opens a Squarespace parking page, so this site is ready to put there when the DNS is pointed at it.

## Edit the words

The page is `index.html`. Sections:

| Section | What it says |
| --- | --- |
| Cover | Name, Raleigh, Apex Waves, the domain |
| Now | Day to day |
| Work | PDF Electric & Supply, then Apex Waves |
| Domain | Why this address |
| Off hours | Impala, Fuji, Triangle car meets, Cause for Paws, Big Brothers Big Sisters |
| Contact | jason.goodman@jpgoodman.net |

Change any sentence that does not sound right. The Impala and the Fuji came from the earlier [site](https://github.com/jason-p919/site) repo. The work history is from the public bio. The email is the one on this GitHub account.

There is no build step. Save the file, commit, and push.

Preview on your machine:

```bash
python3 -m http.server 8765
```

Then open http://127.0.0.1:8765/

## Publish

GitHub Pages, from the `main` branch, folder `/` (root):

1. Repo **Settings → Pages**.
2. Build and deployment: **Deploy from a branch**.
3. Branch `main`, folder `/ (root)`. Save.

Until a custom domain is attached, the site is at:

https://jason-p919.github.io/jpgsupply/

Links in the HTML are relative, so that address and jpgsupply.com both work.

This repo does **not** include a `CNAME` file yet. Adding one now would send the GitHub address to jpgsupply.com, which still shows the Squarespace parking page.

## Point jpgsupply.com here

The name still uses Squarespace DNS, and the site on it is the default “coming soon” page. When you want this repo to answer for the domain:

1. In Squarespace, disconnect that parking site (or replace its DNS records) so the domain can leave the parking page.
2. Add these DNS records:
   - `A` `@` → `185.199.108.153`
   - `A` `@` → `185.199.109.153`
   - `A` `@` → `185.199.110.153`
   - `A` `@` → `185.199.111.153`
   - `CNAME` `www` → `jason-p919.github.io`
3. In this repo, add a file named `CNAME` whose only line is `jpgsupply.com`.
4. In Pages settings, set the custom domain and turn on HTTPS after the records propagate.

`www.jpgsupply.com` should keep the CNAME to `jason-p919.github.io`. The earlier `site` repo had a `CNAME` of `www.jpgsupply.com` and Pages turned off. This repo is the one to use.

## What stays out

The repo is public once Pages is on, and it is meant to be. Do not commit passwords, tokens, private keys, or customer information.
