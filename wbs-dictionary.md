# WBS dictionary

| ID | Description | Deliverable | Owner | Acceptance criterion |
|---|---|---|---|---|
| 1.1 | Implement secure login and logout | Authentication module | Architect | Valid credentials permit login; invalid credentials are rejected. |
| 2.1 | Create course-specific doubt posting | Doubt posting interface and API | Scrum Master & Repository Owner | A student can submit a doubt linked to a course and retrieve it. |
| 3.1 | Connect to external AI service | AI API integration module | Architect | A valid request returns a draft; API failures are handled without publishing an answer. |
| 3.2 | Construct prompts from course context | Prompt construction component | Product Owner | Requests include relevant course context and the student question. |
| 4.1 | Store generated drafts for moderation | Moderation queue | Quality Lead | Every AI draft enters a pending state and appears in the authorized review queue. |
| 4.2 | Implement faculty and TA review | Review interface and workflow | Quality Lead | Authorized reviewers can approve, edit or reject drafts; decisions are recorded. |
| 4.3 | Publish only approved answers | Publication access control | Architect | Students cannot retrieve pending or rejected AI drafts; approved answers are visible. |
| 6.1 | Validate forum and AI workflows | Test cases and test report | Quality Lead | Tests cover posting, AI failures, moderation and publication; critical tests pass. |
