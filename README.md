# Base odometer

An interactive mechanical odometer for teaching kids how counting works in
different number bases (binary, octal, decimal, hex). Wheels spin like a real
odometer; when a wheel rolls past its highest digit it snaps back to 0 and a
small pin nudges the next wheel forward — the same carry used in addition,
made visible.

Open `index.html` directly in a browser, or serve it with any static file
server. No build step, no dependencies.

## Deploying to GitLab Pages

This repo includes a `.gitlab-ci.yml` that publishes `index.html` via
[GitLab Pages](https://docs.gitlab.com/ee/user/project/pages/) on every push
to the default branch. Once pushed, the site is available at:

```
https://<your-username>.gitlab.io/<project-name>/
```

(Pages deploys can take a couple of minutes after the pipeline finishes —
check the project's CI/CD > Pipelines tab for status.)
