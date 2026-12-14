---
name: resume-tailor
description: Tailors a resume to a specific job post without inventing experience. Use when the user shares a resume and a job description, or asks to customize, rewrite or ATS-optimize a resume or cover letter for a role.
---

# Resume tailor

## Inputs
The user's resume (text, PDF or doc) and the job post. If either is missing, ask for it.

## Steps
1. **Read the job post.** Pull out the top 8 to 10 requirements and the exact words used for skills and tools. Rank them by how often and how early they appear.
2. **Map evidence.** For each requirement, find the strongest matching line in the resume. Mark each as Strong, Partial or Missing.
3. **Rewrite bullets.** For Strong and Partial matches, rewrite the bullet as: action verb + what you did + measurable result, using the job post's wording where it is honestly true. Keep each bullet to 1 or 2 lines.
4. **Reorder.** Move the most relevant bullets and projects to the top of each section. Update the summary to 2 lines aimed at this role.
5. **Gaps.** List Missing requirements separately with a suggestion (a project, a course, or how to address it in the cover letter). Never add them to the resume.

## Output
1. Match score before and after (count of Strong matches out of the top requirements).
2. The tailored resume in clean Markdown, single column, no tables or icons (ATS-safe).
3. A "what changed" list.
4. Gaps and suggestions.

## Hard rules
- Never invent titles, dates, employers, numbers or skills. If a number would help, ask the user for it.
- Keep it to one page for under 10 years of experience.
