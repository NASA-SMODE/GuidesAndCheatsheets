# How to contribute

S-MODE Science Team members and the wider community are welcome to share code here, whether it's a whole analysis project, a data-access notebook, or a bug fix to an existing repository. Choose the path that fits what you have.

Please read our [Code of Conduct](CODE_OF_CONDUCT.md) first. If you are new to Git and GitHub, see the [Git/GitHub cheat sheet](git_cheat_sheet.md).

---

## 1. I already have S-MODE code in my own GitHub account (or my institution's)

You do not need to move it. We'd still like to list it so others can find it.

1. Open an issue in the [`.github` repository](https://github.com/NASA-SMODE/.github/issues/new) titled **"Add repository: \<name\>"**, with a link and a one-sentence description.
2. Or, if you're comfortable with pull requests, edit [`profile/README.md`](https://github.com/NASA-SMODE/.github/blob/main/profile/README.md) and add a line to the **Community repositories** table yourself.

If you'd rather host the code in the NASA-SMODE organization, you can **transfer** the repository (*Settings → General → Danger Zone → Transfer ownership*). GitHub redirects the old URL to the new one, and you keep admin rights. Ask an organization owner to approve the transfer.

## 2. I want to start a new repository in the NASA-SMODE organization

1. **Become a member.** Ask an organization owner to invite your GitHub username. Open an issue in [`.github`](https://github.com/NASA-SMODE/.github/issues/new) or contact a current owner.
2. **Start from the template.** Use [TemplateRepo](https://github.com/NASA-SMODE/TemplateRepo) to get the recommended structure (`code/`, `data/`, `figs/`, `environment.yml`, `.gitignore`).
3. **Name it clearly**, for example `SaildroneVelocityGradients` or `DopplerScattVorticity`. Say what the code does, not who wrote it.
4. **Public or private?** Public is encouraged; that's the point of open science. Private is fine while work is in progress or tied to an unpublished paper. Make it public when the paper is out.
5. Add it to the **Community repositories** list on the organization front page (see path 1, step 2).

## 3. I want to improve an existing repository

- **Small fixes** (typos, broken links, a clearer README): edit the file directly on GitHub (pencil icon). GitHub will create a fork and a pull request for you.
- **Larger changes:** fork the repository (or create a branch if you're a member), make your changes, and open a pull request describing what you changed and why.
- **Found a problem but don't have time to fix it?** Open an issue in that repository.

Please don't push directly to someone else's `main` branch. Use a pull request so the repository maintainer can review the change.

---

## What makes a good S-MODE repository

Before you share a repository, check that it has:

- [ ] **A README** that says what the code does, which S-MODE datasets it uses, how to run it, and who to contact.
- [ ] **A license.** Most repositories here use [MIT](https://opensource.org/licenses/MIT). Add it via *Add file → Create new file → `LICENSE` → Choose a license template*.
- [ ] **An environment file** (`environment.yml` for conda, or `requirements.txt`) so others can reproduce your setup.
- [ ] **No large data files.** Download S-MODE data from [PO.DAAC](https://podaac.jpl.nasa.gov/) in your code instead of committing it. Small text files (CSV, JSON) are fine.
- [ ] **No passwords or Earthdata credentials** committed. Use a `~/.netrc` file or environment variables.
- [ ] **A citation**, if the code supports a paper: link the paper in the README. For a citable DOI for the code itself, connect the repository to [Zenodo](https://docs.github.com/en/repositories/archiving-a-github-repository/referencing-and-citing-content).

The [`smode_bams`](https://github.com/NASA-SMODE/smode_bams) and [`Maps`](https://github.com/NASA-SMODE/Maps) repositories are good examples.

## Questions?

Open an issue in [GuidesAndCheatsheets](https://github.com/NASA-SMODE/GuidesAndCheatsheets/issues) or contact an organization owner.
