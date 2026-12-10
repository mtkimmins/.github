# mtkimmins/.github

Default community health files for Mike's GitHub account.

This is a special repository. When it is public and named exactly `.github`
under the `mtkimmins` account, GitHub uses the files in it as defaults for
any repository owned by that account that does not have its own version
of that file.

## What is in here

- `.github/ISSUE_TEMPLATE/airloom-change-request.yml` — the Airloom change
  request form. This is how Mike directs a change from GitHub, on his phone
  or anywhere outside the Muse chat.
- `.github/ISSUE_TEMPLATE/config.yml` — keeps blank issues enabled, so
  public bug reports can still be filed without the Airloom template.

## How to set it up

1. On GitHub, create a new **public** repository:
   - Owner: `mtkimmins`
   - Repository name: `.github`
   - Visibility: **Public** — a private `.github` repo does not work as a default.
   - Do not add a README / .gitignore / license in the web form if you are
     pushing these files from a local copy; or create it empty and push.
2. Push the contents of this folder to `main` in `mtkimmins/.github`.
   The layout in the repo must be exactly:
   ```
   .github/
     ISSUE_TEMPLATE/
       airloom-change-request.yml
       config.yml
   README.md
   ```
3. Create the label `airloom-task` in the `.github` repository **and** in
   every repository where the template will be used, otherwise GitHub
   cannot apply the label from the template. Suggested:
   - Name: `airloom-task`
   - Description: `Change request for Airloom to implement`
   - Colour: `0e8a16` (green) — or any colour you prefer.
4. Test it: in any repo without its own `.github/ISSUE_TEMPLATE` folder,
   go to Issues → New issue. You should see “Airloom change request”.

## How it works, and the catch

- A repo with **no** `.github/ISSUE_TEMPLATE` folder of its own will show
  this Airloom template.
- A repo with **any** file in its own `.github/ISSUE_TEMPLATE` folder will
  ignore the whole default folder. That is all-or-nothing per repo. If a
  repo later gets its own templates, copy `airloom-change-request.yml`
  into that repo too if you still want it there.
- Editing the template here updates the default everywhere at once.
  The template does not get copied into each repo's history or clones.

## Repos this is intended to cover

LTSDM-modder, LTSDM-hack, pediatric-analgesic-calculator,
alberta-prescription-cost-estimator, pharmalta, A1800-webcoder.

## How Airloom uses it

Issues created with this template, labelled `airloom-task`, are picked up
by the scheduled check, oldest first, one at a time. Airloom implements
the change on a branch named `feature/<issue-number>-<slug>`, opens a PR,
and links it on the issue for Mike's review. Nothing is merged without
his approval.
