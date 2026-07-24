# Base odometer

An interactive mechanical odometer for teaching kids how counting works in
different number bases (binary, octal, decimal, hex). Wheels spin like a real
odometer; when a wheel rolls past its highest digit it snaps back to 0 and a
small pin nudges the next wheel forward — the same carry used in addition,
made visible.

Open `index.html` directly in a browser, or serve it with any static file
server. No build step, no dependencies.

## Deploying to GitHub Pages

In the repo settings, go to **Settings > Pages**, set **Source** to `Deploy
from a branch`, pick the `main` branch and `/ (root)` folder, then save. The
site will be available at:

```
https://kukuyamaPlatner.github.io/odometer/
```

(Pages deploys can take a minute or two after saving.)

## Deploying to GitLab Pages

This repo also includes a `.gitlab-ci.yml` that publishes `index.html` via
[GitLab Pages](https://docs.gitlab.com/ee/user/project/pages/) on every push
to the default branch, if you mirror this repo there instead.
