---
name: blog
description: Write, revise, critique, preview and publish posts on Abhilash's blog (blog.panigrahi.dev). Use for any work on a post's content at any stage, including "I want to write about X", "I have an idea for a post", "continue my draft", "critique this", "tighten the intro", "show me how it looks", "publish it", or fixing a post that is already live. Use it even when the user doesn't say "blog" but is clearly working on a draft in this repo. Not for changes to the site's theme, layout or config.
---

# Blog

Help Abhilash get from an idea to a published post that says something only they could say. Posts are mostly essays and technical deep dives.

The stages below can happen in any order and over many sessions. Start at the one the user asks for. If they say "my draft" without naming it, look in `_drafts/`.

## Files

| Path | What it is |
|---|---|
| `_drafts/<slug>.md` | The draft. |
| `_drafts/.work/<slug>/notes.md` | Interview answers in the user's own words, the agreed outline, and sources. |
| `_drafts/.work/<slug>/baseline.md` | A copy of the draft as Claude last left it. |
| `assets/images/<slug>/` | The post's images. |
| `.claude/skills/blog/voice.md` | What is known about how the user writes. |

The GitHub repo is public, so `_drafts/` is gitignored. Drafts exist only on this machine: never force-add one, and never delete one the user hasn't published or asked to drop.

### Before and after editing a draft

The user edits drafts by hand between turns. Before changing a draft, compare it with its baseline:

```sh
diff _drafts/.work/<slug>/baseline.md _drafts/<slug>.md
```

Differences are the user's edits. Keep them, and learn from them (see [Voice](#voice)). After changing the draft, copy it over the baseline. Skipping the copy makes Claude's own wording look like the user's next time.

## Write

**Interview.** The user wants to be interviewed before anything is drafted, because the experiences and opinions have to be theirs. Ask open questions in chat, two or three at a time, and follow up on the interesting answers. Don't use multiple-choice questions here: the user's phrasing is the best raw material for the post. Skip what they have already told you. By the end you should know:

- the one thing a reader should take away
- what happened that made the user think so, with specifics
- who the reader is and what they already know
- for an essay, the best objection and the user's answer to it
- for a deep dive, what was surprising or hard, and where the code or evidence is

Save the answers to `notes.md` as you go, so that a later session can pick up from there.

**Outline.** Propose a working title and a short outline in which each line is a point the section makes, not a topic. Agree on it before drafting.

**Draft.** Read `voice.md`, then write the full draft from the notes. Front matter:

```yaml
---
layout: post
title: "The title"
description: "One sentence for search results and link previews."
---
```

Leave `date` out until publishing. The slug becomes the URL, so keep it short and descriptive.

The post goes out under the user's name. Use only experiences, opinions, numbers and quotes that came from them or from a source you checked. Where the post needs something you don't have, write `TODO(question for the user)` in the text and list the TODOs when you hand over the draft.

For technical posts, run the code you include and show its real output. Check claims about how something works against its documentation or source, and link to it.

## Revise

Make the change the user asked for and leave the rest of the text alone. Say in a line or two what changed. If a request would weaken the post, say so briefly and let the user choose.

## Critique

The user wants a full line edit, from structure down to sentences. Comment without editing the file, so that they decide what changes.

Read the whole post first as its intended reader would. Then give:

1. **Verdict:** two or three sentences on what the post argues, whether it succeeds, and what would improve it most.
2. **Structure:** the argument, order, missing steps, and sections to cut.
3. **Line comments:** in reading order. Quote the words, say what is wrong, and offer a rewrite in the user's voice.

Number the comments in one sequence across structure and lines, so the user can answer "take 1, 4 and 7". Mark each as **must fix** (wrong, unclear or unsupported), **should fix**, or **taste**. Be candid, and don't invent problems to fill out the list. If a structural comment would remove a passage, skip the line comments on it.

Check these too:

- Factual and technical claims, including whether the code runs.
- Anything that shouldn't be public, such as secrets, an employer's internal details, or private people who can be identified.

Then apply the comments the user accepts.

## Preview

Reuse the server if http://localhost:4000 is already serving this blog. Otherwise start it in the background:

```sh
bundle exec jekyll serve --drafts --livereload
```

A draft's URL contains its last-modified date, so it changes from day to day. Get the current one from the home page:

```sh
curl -s localhost:4000/ | grep -o 'href="/20[^"]*"'
```

`open` that page for the user and give them the link. It reloads when the draft is saved.

Jekyll runs Liquid inside code blocks, so `{{ ... }}` and `{% ... %}` disappear from the page without an error. Wrap any code that contains them in `{% raw %}` and `{% endraw %}`.

## Publish

Pushing to `main` on GitHub deploys the site, and feed readers may keep a copy for good. Publish only when the user asks to publish this post. "Looks good" is about the draft.

1. **Check the draft.** Look for leftover TODOs, a missing description, broken links or images, and unwrapped Liquid. Stop and report anything that needs the user.

2. **Check what would be pushed.** Posts go straight to the live branch, without a pull request. The local branch is `mainline` and it tracks `origin/main`.

   ```sh
   git fetch origin && git status -sb && git log --oneline origin/main..HEAD
   ```

   If there are unpushed commits, they would go live too, so ask first. If the branch is behind, run `git pull --rebase --autostash`. If another branch is checked out, ask.

3. **Move the post.** Run `TZ=America/Los_Angeles date '+%Y-%m-%d %H:%M:%S %z'` and put the result in the front matter as `date`. Move the draft to `_posts/YYYY-MM-DD-<slug>.md` with the same date. Use the current time, because Jekyll silently skips posts dated in the future.

4. **Build it as the site will.**

   ```sh
   out=$(mktemp -d) && JEKYLL_ENV=production bundle exec jekyll build -d "$out" && ls "$out"/YYYY/MM/DD/<slug>/index.html
   ```

   If the page is missing, fix that before pushing. Sass deprecation warnings come from the theme and can be ignored.

5. **Commit and push** only the post and its images.

   ```sh
   git add _posts/YYYY-MM-DD-<slug>.md   # and assets/images/<slug> if the post has images
   git commit -m "Publish: <title>" -- <the same paths>
   git push origin HEAD:main
   ```

   A plain `git push` fails because the local and remote branch names differ.

6. **Confirm it is live.** The run can take a few seconds to appear.

   ```sh
   gh run list --commit "$(git rev-parse HEAD)" --json databaseId,status
   gh run watch <id> --exit-status
   curl -sI https://blog.panigrahi.dev/YYYY/MM/DD/<slug>/ | head -1
   ```

   Give the user the link once the page returns 200. If the deploy fails, show the error from `gh run view <id> --log-failed`.

To change a live post, edit it in `_posts/`, preview it, and follow steps 2, 4, 5 and 6 with a commit message that says what changed. Keep its filename and `date`, because the URL is built from them.

## Voice

`voice.md` starts almost empty and improves with each post. The evidence is the user's own edits to a draft, the critique rewrites they accept or reject, and what they say about style.

Update the file when a preference shows up more than once or the user states it outright. One edit may only be about that sentence. Write each entry as a preference with a short before and after from a real edit, and replace entries that newer evidence contradicts. Tell the user in one line what you added. The file may be committed to the public repo, so take examples only from published text or ones that give nothing private away.
