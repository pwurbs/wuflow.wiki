# Overview
wuFlow is a simple, modern, and lightweight issue tracking and planning application. It is designed to combine the immediate visual overview of a classic Kanban board with structural planning capabilities to help you organize tasks effectively without unnecessary complexity.
This tool wants to help you to organize, balance and track the work in a team to achieve a better **flow** of work by a transparent visualization. This is one of the main intentions of a [Kanban board](https://en.wikipedia.org/wiki/Kanban_board).
The usage is not limited to software development teams, it can be used by any person, group or even families that wants to organize and track their work.

<img width="1000" alt="board" src="https://github.com/pwurbs/wuflow/blob/main/docs/screenshots/board.png" />

## Intentions
We developed this tool having the following goals in mind:
- Create a **modern and lightweight** issue tracking solution focused on the mostly used core functions to ensure a good **flow** of work.
- Can be used **without expensive subscriptions** or being forced into the cloud.
- **Cover the core functions of legacy issue management tools** like Jira.
- **Avoid the complexity of existing solutions** like Jira for more stability, higher security, easy configuration and lower costs. 
- Bridge the gap between **structured Kanban management** and **daily planning**.
- Provide **full topic/task transparency** to a team, group or family.
- Don't rely on **heavy frameworks** or libraries which require dedicated skills and knowledge.
- Ensure **"Security by Design"** through strict headers, CSRF/XSS prevention, and rigorous testing.
- Slim and **modern software architecture** using only Go and Vanilla JavaScript.
- Rely only on **few dependencies** to significantly reduce the **supply chain attack surface**.
- **No tracking**, telemetry or any other "calling home" functions.
- **Easy** to deploy and use.
- **100% Open Source**.

## Features
- **Intuitive Planning & Kanban**: Combine flexible daily planning with a classic Kanban board view to easily organize your workflow side-by-side.
- **Projects**: Projects allow you to separate the visibility of issues for different teams, projects or topics. Each issue belongs to exactly one project.
- **Configurable Board Columns**: Adapt the board per project according to your workflow.
- **Subtasks & Deadlines**: Break down larger issues into smaller, actionable tasks with individual deadlines.
- **Activity & Comments**: Discuss an issue with Markdown comments and track a full, automatic history of every status, field, and task change.
- **Custom Labels**: Categorize and color-code issues with an easy-to-use label management system per project.
- **Advanced Filtering & Search**: Quickly find issues by filtering based on labels, priority, assignees, or text search.
- **Multi-user Support**: Built-in user management with role-based access, allowing safe concurrent editing of issues.
- **Rich Text Markdown Editor**: Write readable issue descriptions using a built-in Markdown editor with formatting tools and live preview.
- **Prioritization & Assignment**: Assign issues directly to specific users and flag important work with High Priority  and order the issues per column.
- **Backlog Management**: Use the backlog view to plan your work by sorting issues and assigning them to releases.
- **Release Management**: Group issues into named, time-boxed releases, track progress with a visual indicator, assign an owner, and publish releases to close them and archive completed work.
- **Issue Archiving**: Keep your active board clean by archiving completed issues for later reference.
- **No dependencies** on external services or libs during runtime. Allows for air-gapped deployments.
- More features to cover core functions for agile teams are coming.

The app is currently only tested to run in the Chrome browser.

## Outlook
We plan to add the following features in the future:
- Dependencies between Issues
- Links between issues
- Light mode
- Private Issues
- Postgres support
- Horizontal scalability
- OIDC support
- Project-scoped roles
- File Upload
- Prometheus metrics
- ...