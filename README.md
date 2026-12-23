# Sawubona Commons: content for the datahub

Everything about the Sawubona Commons datahub that is Sawubona's own: its
name and addresses, colours and font, logos, texts and pages. The application
itself is [p-322/datahub](https://github.com/p-322/datahub), which holds
nothing of any one customer and is built against a folder like this one.

| File | What it holds |
| --- | --- |
| `settings.json` | The site's name and address, how its nanopublications are signed, partner logos, the funding statement, the font. |
| `theme/theme.json` | Colours, font names, shadows. |
| `theme/fonts/` | Montserrat, the cross-platform stand-in for Avenir Next. |
| `texts/en.json`, `texts/nl.json` | The interface texts Sawubona words differently from the datahub. |
| `pages/en/`, `pages/nl/` | The about, FAQ and contact pages. |
| `styles.css` | Sawubona's own stylesheet: it hides the language menu, because the site is in English only. The Dutch texts and pages are here because the datahub asks for both languages; nobody sees them. |
| `branding/` | The photograph on the home page, the partner logos, the funders' emblems. |

## Seeing a change

With the datahub checked out beside this repository:

    cd ../datahub
    npm run content -- ../sawubona-content
    npm run dev

`npm run content` checks this folder first and names what is wrong with it:
a missing file, a text the datahub does not have, a logo that
`settings.json` names but that is not here.

## Which datahub this is built against

The file `datahub-version` names one version of p-322/datahub: a tag or a
commit. Every build here uses exactly that version, so a change to the
datahub reaches this site only when that file is changed.

## What a push does

`.github/workflows/build-image.yml` builds the site as a container image and
starts it once to see that it answers. On a pull request that is all. On a
push to `main` the image is then pushed to `ghcr.io/p-322/sawubona-content`,
tagged `main` and with the commit. Putting a new image on the server is a
separate step, in p-322/devops.

## What must not change

`idPrefix` and everything under `nanopub` in `settings.json`. People,
communities and published nanopublications carry these values, and a
nanopublication cannot be edited afterwards.
