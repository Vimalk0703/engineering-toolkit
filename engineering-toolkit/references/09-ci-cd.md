# 9. CI/CD: automate build, test and deploy

**Plain words:** every time the code changes, a machine builds it, runs the tests and deploys it,
the same way each time. CI is the build and test part. CD is the deploy part.

**Applies when:** the app is live or about to be, and changes will keep coming. A one off script or
a throwaway demo does not need it.

**Check for**
- The code is in git with a remote (for example GitHub).
- A pipeline runs on every push or pull request: install, build, lint, tests. Look for
  `.github/workflows/`, or the host's build settings (Vercel, Netlify and the like).
- A failed test blocks the deploy.
- Deploys come from the pipeline or the host's git integration, not from someone's laptop.
- Preview or staging deploys for changes before production.
- Secrets live in the pipeline's or host's secret store, not in the workflow file.
- Database changes are applied by migration files in the repository, in a known order.
- The main branch is protected from direct pushes where a team is involved.

**Common failures:** deploying by hand from a laptop; a pipeline with no tests in it; tests that
fail but deploy anyway; the only copy of the code on one machine.

**Minimum bar:** git with a remote, automatic build and tests on each change, deploy from git,
a preview before production.
**Can wait:** multiple environments, release approvals, canary releases.

**How to verify:** read the workflow and host config files. Whether the last runs passed is in the
provider dashboard: Unknown unless you can read it. Do not push, deploy or change pipeline settings
during a check.

**Ask the owner:** "How does a change reach your live app today, step by step?"
