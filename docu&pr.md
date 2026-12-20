# Docs and PR tasks: katori-andaza

You write down what this project is, how to join it, and what the model assumes. Then you tell people outside the club about it. PR here means press and outreach, not pull requests. You'll be chasing whoever owns the Python core a lot, because you can only document what's real, and half of it isn't built yet.

## Start here

- [ ] Write docs/glossary.md with 10 terms (shear-thinning, viscosity, diffusion, convection, thermal conductivity, sensitivity and so on), two sentences each, in words a first-year would follow (small)
- [ ] Create the GitHub labels we need (good first issue, blocked, needs-physics-input, one per team) and apply them to open tasks (small)
- [ ] Write a three-sentence pitch for the top of the README and ask two friends outside engineering if it makes sense (small)
- [ ] Write CONTRIBUTING.md covering how to pick a task, how to name branches, and who reviews pull requests (small)

## Core work

- [ ] Write docs/model-assumptions.md listing every simplification (container shape, constant burner power, evaporation ignored or not, lid on or off, dal treated as a power-law fluid) with one line on why each is there (large)
  - Needs: the Python core owner to tell you what the code actually does.
- [ ] Write docs/results-format.md describing the JSON the simulator outputs, with one sample file all three app teams can load (medium)
  - Needs: the Python core owner to confirm field names.
- [ ] Write a 600-word explainer on why dal thins when you stir it and why spices spread unevenly, with no equations (medium)
- [ ] Add issue templates for task, bug and physics question under .github/ISSUE_TEMPLATE (small)
- [ ] Write a short guide to reading the plots, with annotated screenshots of the temperature and concentration charts (medium)
  - Needs: the Python core owner to produce a first working plot.
- [ ] Draft a 250-word press note for the college newsletter and the department notice board (medium)
  - Needs: Event management to lock the date and venue.
- [ ] Post a weekly update in GitHub Discussions for the first four weeks: what finished, what's stuck, what's next (small)

## If you have time

- [ ] Collect five textbook chapters or papers on power-law fluids and heat transfer, with one line each on what's useful and what's too advanced (medium)
- [ ] Ask a physics or chemical engineering faculty member to read the explainer for mistakes, and log their corrections in an issue (small)
- [ ] Write a blog post called "how we modelled a katori" for the club site or Medium (medium)

## Questions you'll probably have

**How technical should the docs be?**
Two layers. The explainer is for anyone. The model-assumptions page is for people who'll change the code. Don't merge them.

**What do I do when the physics isn't decided yet?**
Write the section with a "not decided yet" line and open an issue. Don't guess and make it sound official.

**Do I need to understand the maths?**
Enough to notice when a sentence is wrong. Ask the core owner to walk you through the model once, then write it up and have them check it.
