# mealscape-legal

The two pages App Store Connect requires for **MealScape**, hosted with GitHub
Pages:

| Page | Used as |
| --- | --- |
| [`privacy.html`](https://moschinski.github.io/mealscape-legal/privacy.html) | Privacy Policy URL |
| [`index.html`](https://moschinski.github.io/mealscape-legal/) | Support URL |

This repository is public because both URLs have to be reachable by anyone,
including App Store review. The app's source lives elsewhere and stays private.

## Do not edit the HTML here

Both files are **generated**. The source of truth is `docs/app-store/privacy-policy.md`
in the MealScape repo, and the generator is `scripts/make_legal_site.py`:

```sh
python3 scripts/make_legal_site.py     # writes docs/app-store/site/*.html
cp docs/app-store/site/*.html <this repo>/
git commit -am "update privacy policy" && git push
```

Editing the HTML by hand makes the published policy drift from the version the
app's own documentation describes, which is the one failure mode that actually
matters here: App Store review reads the live page, not the repo.

Re-publish after **every** change to the policy.

The pages are deliberately self-contained — no CDN, no external stylesheet, no
font download — so they render identically wherever they are hosted and cannot
break because something third-party went away.
