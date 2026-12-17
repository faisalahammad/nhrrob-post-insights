# Skill: Review a Pull Request

How a pull request into `dev` of **NHR Post Insights** is reviewed, whoever or whatever wrote it. The goal is secure first, then minimal: the smallest change that fully does the job. Robin merges; the review ends at an approval or a change request.

## Step 1: Is it wanted?

Open the issue the pull request names.

- **Labelled `help wanted`:** go on.
- **No issue, or `needs-triage`:** thank the contributor, say the issue hasn't been checked yet, and leave the pull request for Robin to decide. If he says no, close it kindly and record the decision in `.ai/PRD.md` and `docs/DECISIONS.md`.
- **Wider than the issue:** only the issue's scope is reviewed. The rest goes into a request to trim.

## Step 2: Small or large?

- **Small:** docs, CI, wording, or under about 100 changed lines, touching nothing where a bug would be a blocker. Review the diff directly.
- **Blockers** (the rules in `CLAUDE.md`): anything a visitor could be identified by (cookies, storage, IP, user agent, a full referrer), an outside request, the two open tracking routes (`POST /view` and `/time`), the gate on `GET /stats` and `/posts` (`Rest::can_view()`), `Installer` (creating, migrating or dropping a table), `uninstall.php`, and anything that runs on every request.
- **Large or a blocker:** before reading the diff, write the smallest version you would merge, from the issue alone, on a branch of your own. Then compare. Reading a large diff first pulls the review towards its size and design. Your own version answers "is all of this needed?"

## Step 3: Check it

- Run `npm run lint:js`, `npm run build`, `composer phpcs` and `composer test:unit` on the branch, and confirm CI is green. A first-time contributor's workflows wait for Robin's approval on the pull request's Checks tab. If CI fails for a reason outside the pull request, fix that in `dev`, then rerun it.
- Read every changed line for escaping, sanitizing, nonces and capability checks, and look for anything that could store data about a visitor, lose counted views, or slow every request.
- Test it in a real browser on a local site (Playwright), including the path the change could break. Take screenshots of any UI change, in light and dark.
- Check that the pull request says what it changes and why, how it was tested, what it left out and why, that it carries Props, and that `docs/DECISIONS.md` gets a row when it adds a tool, check, dependency or rule.

## Step 4: Answer

Open with a real thank-you that names something the contributor did well.

- **Good to go:** approve, saying what was tested. Add an "After release" checklist to the issue when something can only be checked on a live site. Tell Robin it is ready to merge.
- **Needs changes:** request changes, with inline comments on the lines concerned. Ask for less code rather than more, and say gently that small pull requests are the quickest to review and merge.
- **Needs a different shape:** when the changes are large, also open a draft pull request with your version, marked "reference, not for merging", and close it once the contributor's pull request lands. Their pull request is the one merged, with their Props.

## Step 5: After the merge

Merging into `dev` doesn't close the issue; the release does. The issue should show `merged-to-dev` and no longer `help wanted` or `needs-triage`. When this repo has `.github/workflows/merged-to-dev.yml`, check it did that; until then, change the labels by hand.
