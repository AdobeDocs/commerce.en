---
name: publish-information-center-article
description: "Prepare and publish Adobe Commerce Information Center Insights and guidance articles from Jira intake tickets, including articles submitted under an epic. Use when asked to run the Information Center publication pipeline, prepare an intake article for publication, or publish an Insights and guidance article. Preserve submitted content, validate Experience League guidelines, generate review reports, commit scoped changes, and open a pull request with the new-topic label."
argument-hint: "Jira article ticket URL or key, and optional epic key"
---

# Information Center article publication pipeline

## Inputs and safeguards

- Require an article ticket URL or key. Read its description, source material, attachments, suggested placement, author details, reviewers, and publication timing.
- If an epic is provided, identify its article tickets and run this pipeline for each requested article. Do not invent an epic or process unrequested tickets.
- Inspect the branch, repository guidance, and worktree before editing. Preserve unrelated changes and stage only files belonging to this publication.
- Use a dedicated article branch. Confirm the target branch or publication timing with the user if the article describes an unreleased capability.
- Preserve the submitted content, claims, examples, ordering, and author voice. Do not rewrite for style, shorten, expand, or reorganize content without explicit approval.
- Correct clear grammar or syntax errors. Correct technical inaccuracies only with authoritative evidence; ask if a correction could change meaning or if evidence is inconclusive.
- Before acting on review comments, present the proposed changes and ask the user which to apply. Do not edit, reply, or resolve threads automatically. Keep deferred content questions open for the SME and record the user's decisions in the content-change report.
- Ask about missing or ambiguous information. Do not infer author titles, photo permissions, unsupported metadata, source approval, launch status, or substantive corrections.
- Keep internal source material and reports in the session workspace unless the user requests another appropriate location. Never put internal URLs, credentials, intake details, or unapproved material in published content or public PR descriptions.
- Use available authenticated tools for source retrieval. If access fails, request sign-in or the source file; never substitute a login page, search summary, or reconstructed draft for the submitted article.
- Load the applicable Adobe document structure, Markdown syntax, editorial style, SEO and discovery, localization, content cohesiveness, and Commerce glossary skills before authoring or validating.

## Process

### Step 1: Create the article Markdown file

1. Retrieve the actual submitted article, not just the intake description. Retain a source copy in the session workspace for comparison.
1. Read representative articles and the internal governance guidance in `help/information-center/guidance-and-insights/`.
1. Use the ticket's **Suggested placement** to select the subfolder under `help/information-center/guidance-and-insights/`. Ask if it is missing or ambiguous.
1. If the source is Markdown, create a new Markdown article in that location. Otherwise, convert the source to Markdown using existing article patterns without changing its meaning or dropping content.
1. Use a descriptive, lowercase, hyphenated filename. Add the required title and description metadata and one sentence-case H1.
1. Follow verified metadata patterns without copying generated identifiers such as `exl-id`, `TQID`, or review timestamps. Use only verified taxonomy values.

### Step 2: Update the overview and TOC

1. Add a descriptive article link and a source-grounded summary to the **Start exploring** article index in `help/information-center/guidance-and-insights/overview.md`. Preserve the heading and every existing article entry and summary; do not replace the index or remove entries unless the user explicitly approves.
1. Add the article under Insights and guidance in `help/information-center/TOC.md`, following the existing syntax, indentation, and ordering.
1. Preserve existing section IDs and entries. Confirm the article is listed only once across TOCs and has no broken local links.
1. Compare the overview index with the base branch: all existing entries must remain, and the new article must appear exactly once. Verify the pushed branch also contains the complete index. Distinguish the unpublished PR version from the live page; the new entry will not appear in production until the publication changes are merged and deployed.
1. Ask before adding a new top-level navigation section, which requires information architecture review.

### Step 3: Generate and add the banner

1. Inspect existing Insights and guidance banners for dimensions, palette, composition, and article markup.
1. Generate an original banner inspired by the submitted article. A self-contained SVG is suitable when it matches existing patterns.
1. Store it in `help/information-center/assets/guidance-and-insights/` with a descriptive filename and reference it from the article.
1. Copy supplied article figures into the same assets folder without altering the originals. Rename copies based on their contents, using lowercase hyphenated names, and update every article reference. Verify byte-identical copies before committing. If an existing repository hook losslessly optimizes them, verify identical dimensions and decoded pixels afterward; ask before accepting any visual change.
1. Add descriptive alt text. Keep assets within Experience League size limits, avoid external dependencies or executable SVG content, and retain editable source when applicable.
1. Render and inspect the banner for legibility, clipping, contrast, and consistency. Do not claim visual validation if only source or XML checks were possible.
1. Ask about uncertain branding, imagery, permissions, or text treatment.

### Step 4: Add the author byline

1. Follow the existing article pattern for the byline placement and HTML table.
1. Use the verified author name and publication title. Ask if the supplied role is shorthand or the intended public title is unclear.
1. Search `help/information-center/assets/guidance-and-insights/` for the author's portrait.
1. If the picture is missing, prompt the user to add it; do not invent a portrait or substitute another person's image.
1. If the relevant portrait is untracked or its approval is unclear, confirm that it is the intended publication asset before including it.
1. Use descriptive portrait alt text and match the existing image dimensions.

### Step 5: Validate and report

Generate an initial Experience League validation report before correcting findings. Save it in the session workspace and surface it to the user.

For each finding, include severity, file and line, quoted evidence, the relevant rule or technical source, the proposed correction, and whether user approval is needed.

Check:

- Required metadata, documented field values, title and description limits, H1 alignment, and generated identifiers.
- Heading hierarchy, anchors, Markdown and HTML support, list formatting, code fences, and ExL component syntax.
- Navigation, inbound links, local paths, external links, image references, alt text, asset sizes, and banner/byline rendering.
- Grammar, spelling, punctuation, capitalization, terminology, localization tags, clarity, and content cohesiveness.
- Technical claims against authoritative product documentation or approved source material, including availability and launch timing.
- Fidelity to the submitted source: no omissions, added claims, unintended meaning changes, or unrelated edits.

Distinguish publication blockers from advisory style findings. Report stylistic concerns without silently rewriting the article. Use existing validation tooling when available; explicitly identify manual checks and unavailable checks. Do not treat preview rendering as proof of Experience League compatibility.

### Step 6: Fix findings

1. Correct unambiguous grammar, syntax, formatting, link, metadata, and asset-wiring errors without changing meaning.
1. Ask the user about substantive edits, uncertain technical corrections, missing evidence, or stylistic rewrites.
1. Revalidate the affected surfaces and compare against the retained source.
1. Update the report with fixed, approved, deferred, and blocked findings. Do not mark the article publication-ready while blockers remain.

### Step 7: Commit the prepared article

1. Verify that the scoped article changes are ready and that unrelated work is excluded.
1. Stage only the article, overview, TOC, approved assets, and the publication skill if it was created or updated for this task.
1. Commit with the article ticket ID and a descriptive message. Include the required coauthor trailer.
1. Allow existing repository hooks to finish. Inspect their results and revalidate any transformed assets before continuing.

### Step 8: Review committed changes

1. Review all committed changes for this publication, including the full article, overview, TOC, byline, banner, and workflow changes.
1. Review against the retained source and applicable ExL guidance, not just the diff summary.
1. Create a committed-change review report in the session workspace with evidence, errors, and validation limitations.
1. Present findings and proposed changes to the user before applying review corrections. Apply only approved corrections; do not assume.
1. Revalidate fixes and update the report.

### Step 9: Commit review corrections

Commit any new scoped corrections with a descriptive message and required coauthor trailer. If no corrections were necessary, record that result instead of creating an empty commit.

### Step 10: Generate the PR body

1. Invoke `create-pr-body`.
1. Compare committed branch changes against the confirmed base; exclude unrelated worktree changes.
1. Follow the repository PR template and contribution requirements. Invoke `exl-construct-product-url` for affected Experience League pages.
1. Include source-grounded purpose, full affected-page URLs, the bare ticket ID, validation status, and any outstanding launch or reviewer gates.
1. Include the required `new-topic` label checklist and qualifying What's New digest. Keep internal URLs out of the PR body.
1. Save the generated body in the session workspace.

### Step 11: Commit remaining changes and push

1. Commit any remaining scoped changes; do not create an empty commit or commit session reports merely to satisfy this step.
1. If committed content changed after body generation, regenerate the PR body.
1. Verify the final branch contents and push the dedicated branch to the appropriate remote without force.
1. Do not include unrelated untracked files or amend existing commits without explicit approval.

### Step 12: Create the PR

1. Invoke `create-pull-request` and create the PR using the generated body and confirmed base branch.
1. Add the exact `new-topic` label and verify that it is present.
1. Check the remote PR's head, base, body, labels, and validation status. Report pending or failed checks accurately.
1. Return the PR link, validation and review report links, and any remaining publication gates.
1. Do not merge automatically or represent PR creation as production publication.

### Step 13: Attach publication reports to Jira

1. Create two separate Markdown reports for the article ticket:
   - **ExL validation fixes:** list errors actually corrected, with before/after evidence and verification. Distinguish manual guideline checks from automated lint or pipeline results. Keep unresolved findings separate; never list a deferred issue as fixed.
   - **Content changes and SME questions:** compare the submitted source with the current article. Record prose, metadata, heading, formatting, byline, image, and alt-text changes. Distinguish pipeline edits from later contributor changes, and flag meaning changes and unresolved review comments for SME approval.
1. Include the PR link, article path, reviewed commit, validation status, user decisions, and outstanding publication/GA gates. Do not claim the article is unchanged or fully approved if later commits changed its meaning.
1. Save the reports in the session workspace; do not commit internal review reports into published content.
1. Check existing ticket attachments and comments to avoid duplicating reports. Attach both reports to the article ticket using an authenticated Jira tool.
1. Add a Jira comment explaining each report's purpose, naming the attachments, and requesting answers to the outstanding SME questions. State the merge hold explicitly.
1. Verify both attachments and the explanatory comment were stored. If an upload times out, check attachments before retrying.
1. If later changes affect the reports, attach clearly versioned updates and identify which earlier reports they supersede. Surface the report links and remaining questions to the user.
