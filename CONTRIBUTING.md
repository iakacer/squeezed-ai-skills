# Adding a skill

1. Check the license first. Never add a skill whose license doesn't allow redistribution. Link to it in the README instead, with status "Saved".
2. Pick one main subcategory and create `<category>/<subcategory>/<name>/`. A skill lives in exactly one folder and is never duplicated.
3. Put three files in that folder:
   - `SKILL.md`
   - `LICENSE`: the original license
   - `SOURCE.md`: where it comes from, the author, the license and the upstream commit SHA
4. Add a row to the README table under that subcategory: Skill, What it does, Tags, Source, Status. Tags are the areas the skill touches. Status is "Using" or "Saved".
5. Under each other subcategory you tagged, add a "Related" line that links back to the skill's folder.

Delete the subfolder's `.gitkeep` once it holds a skill. Don't include personal info, tokens or private paths.
