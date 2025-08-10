# Sprint Planning

**You don't need to document your project this way. This is just a guideline in case you're in search of one. You can organise your project deliverable based on user stories / requirements and keep track of them during the semester.**

Sprint Details (Or deliverable details - Part 1A, Part 1B, Part 2, Part 3)
- **Sprint Number:** [Sprint #]
- **Start Date:** [YYYY-MM-DD]
- **End Date:** [YYYY-MM-DD]
- **Sprint Goal:** [Brief description of the sprint’s main objective]

Sprint Backlog
| ID  | User Story | Priority | Estimation | Assignee | Status |
|----|------------|----------|------------|----------|--------|
| US1 | [User Story Description] | [High/Medium/Low] | [Story Points] | [Name] | [Not Started/In Progress] |
| US2 | [User Story Description] | [High/Medium/Low] | [Story Points] | [Name] | [Not Started/In Progress] |

Tasks Breakdown
| Task ID | Task Description | Related User Story | Assignee | Estimation | Status |
|---------|------------------|---------------------|----------|------------|--------|
| T1 | [Task Description] | [User Story ID] | [Name] | [Hours/Days] | [Not Started/In Progress] |
| T2 | [Task Description] | [User Story ID] | [Name] | [Hours/Days] | [Not Started/In Progress] |

Dependencies & Risks
- **Dependencies:** [List of dependencies that could impact the sprint]
- **Risks:** [Potential risks and mitigation strategies]

Sprint Commitments
- [Commitment 1]
- [Commitment 2]
- [Commitment 3]

Notes
[Any additional notes related to the sprint planning meeting]

---

# Sprint Planning [EXAMPLE]

Sprint Details
- **Sprint Number:** 5
- **Start Date:** 2025-02-20
- **End Date:** 2025-03-05
- **Sprint Goal:** Implement user authentication and improve dashboard performance.

Sprint Backlog
| ID  | User Story | Priority | Estimation | Assignee | Status |
|----|------------|----------|------------|----------|--------|
| US1 | As a user, I want to sign up and log in securely so that I can access my personalised dashboard. | High | 8 | Maria | Not Started |
| US2 | As a user, I want my dashboard to load within 2 seconds so that I can access my data quickly. | High | 5 | Eduardo | In Progress |
| US3 | As an admin, I want to reset user passwords so that I can assist users who forget their credentials. | Medium | 3 | Michael | Not Started |

Tasks Breakdown
| Task ID | Task Description | Related User Story | Assignee | Estimation | Status |
|---------|------------------|---------------------|----------|------------|--------|
| T1 | Design login and signup UI | US1 | Maria | 4h | In Progress |
| T2 | Implement backend authentication logic | US1 | Maria | 12h | Not Started |
| T3 | Optimise dashboard API response time | US2 | Eduardo | 8h | In Progress |
| T4 | Implement password reset feature | US3 | Michael | 5h | Not Started |

Dependencies & Risks
- **Dependencies:** 
  - User authentication depends on database configuration.
  - Dashboard optimisation requires API profiling data.
- **Risks:**
  - Authentication implementation may introduce security vulnerabilities.
  - API optimisation may require significant database restructuring.

Sprint Commitments
- Ensure secure authentication is functional and tested.
- Reduce dashboard load time to below 2 seconds.
- Implement and test password reset functionality.

Notes
- The team will conduct mid-sprint check-ins to review progress.
- A security audit will be performed on the authentication module before release.

---

# Sprint Review

Sprint Details
- **Sprint Number:** [Sprint #]
- **Start Date:** [YYYY-MM-DD]
- **End Date:** [YYYY-MM-DD]
- **Duration:** [E.g., 90 minutes for a two-week sprint]
- **Agile Framework:** [Scrum/Kanban]

Attendees
- **Development Team**
- **Scrum Master**
- **Product Owner**
- **Stakeholders**

Sprint Goal
- [Brief summary of the sprint’s main objective]

Completed Work
| ID  | User Story | Status | Notes |
|----|------------|--------|-------|
| US1 | [User Story Description] | Done | [Notes on progress] |
| US2 | [User Story Description] | Done | [Notes on progress] |
| US3 | [User Story Description] | Done | [Notes on progress] |

Incomplete Work
| ID  | User Story | Reason for Incompletion | Next Steps |
|----|------------|------------------------|------------|
| US4 | [User Story Description] | [Reason why it was not completed] | [Planned actions] |

Demonstration
- **What was demonstrated:** [Summary of features or tasks demonstrated]
- **Demo Format:** [Casual demo session or formal presentation]
- **Feedback received:** [Key feedback points from stakeholders and team]

Sprint Metrics & Insights
- **Velocity:** [Number of story points completed]
- **Burndown Chart Analysis:** [Summary of trends]
- **Quality Metrics:** [Bugs found, test coverage, etc.]

Stakeholder Feedback
- [Key feedback points]
- [Suggested improvements]
- [Any scope adjustments based on feedback]

Retrospective Insights
- **What went well:**
  - [Positive aspect 1]
  - [Positive aspect 2]
  - [Positive aspect 3]

- **What could be improved:**
  - [Improvement 1]
  - [Improvement 2]
  - [Improvement 3]

- **Action Items:**
  - [Action 1] - Assigned to: [Name] - Due by: [Date]
  - [Action 2] - Assigned to: [Name] - Due by: [Date]

Next Steps
- [Plan for the next sprint based on the feedback and learnings]

Notes
[Any additional notes related to the sprint review]

---

# Sprint Review [EXAMPLE]

Sprint Details
- **Sprint Number:** 5
- **Start Date:** 2025-02-20
- **End Date:** 2025-03-05
- **Duration:** 90 minutes
- **Agile Framework:** Scrum

Attendees
- **Development Team:** Maria, Eduardo, Michael
- **Scrum Master:** David
- **Product Owner:** Emma
- **Stakeholders:** Product management team, security analyst

Sprint Goal
- Implement user authentication and improve dashboard performance.

Completed Work
| ID  | User Story | Status | Notes |
|----|------------|--------|-------|
| US1 | As a user, I want to sign up and log in securely so that I can access my personalised dashboard. | Done | Fully implemented with encryption and two-factor authentication. |
| US2 | As a user, I want my dashboard to load within 2 seconds so that I can access my data quickly. | Done | Optimised API response time and reduced load times to an average of 1.8 seconds. |
| US3 | As an admin, I want to reset user passwords so that I can assist users who forget their credentials. | Done | Password reset functionality is working, with email verification. |

Incomplete Work
| ID  | User Story | Reason for Incompletion | Next Steps |
|----|------------|------------------------|------------|
| US4 | As a user, I want to update my profile securely so that my personal information remains safe. | Backend validation issues and unexpected bugs. | Debug and complete in Sprint 6. |

Demonstration
- **What was demonstrated:** 
  - User authentication with secure login and signup.
  - Optimised dashboard with improved performance.
  - Admin password reset functionality.
- **Demo Format:** Live demo with a walkthrough of implemented features.
- **Feedback received:**
  - Stakeholders appreciated the improved performance.
  - Suggested adding a security log for admin actions.
  - Request to refine UI for the password reset page.

Sprint Metrics & Insights
- **Velocity:** 16 story points completed.
- **Burndown Chart Analysis:** Consistent progress with a slight delay due to bug fixes.
- **Quality Metrics:** 
  - **Bugs found:** 3 major, 5 minor (all but 1 major bug fixed).
  - **Test coverage:** 85% on newly added authentication features.

Stakeholder Feedback
- Positive feedback on performance improvements.
- Requested a security log feature for admin actions.
- Suggested minor UI tweaks for the password reset process.

Retrospective Insights
- **What went well:**
  - Authentication was implemented securely with minimal blockers.
  - Dashboard performance was significantly improved.
  - Good collaboration between frontend and backend teams.

- **What could be improved:**
  - More time should have been allocated for backend validation testing.
  - Need better tracking of dependencies for smoother development flow.
  - UI testing should be included earlier in the sprint.

- **Action Items:**
  - Implement security logs for admin actions - **Assigned to:** Maria - **Due by:** 2025-03-10.
  - Debug and finalise profile update feature - **Assigned to:** Eduardo - **Due by:** 2025-03-12.
  - Improve dependency tracking in project management tools - **Assigned to:** Michael - **Due by:** 2025-03-15.

Next Steps
- Plan Sprint 6 to focus on profile update functionality.
- Implement requested security enhancements.
- Incorporate UI improvements based on feedback.

Notes
- Overall, this sprint was successful, with key goals met.
- Next sprint should focus on refining and stabilising authentication features.

