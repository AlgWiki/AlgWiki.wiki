Once the site is usable (is hosted and has working signup/login and challenges) it will enter alpha. Below is a rough list of things which should be done before it reaches public beta. Once in beta, the final bits which need tweaking will be completed before the final release.

### Website pages

- Single-page app router
- Home page
- Challenges page (currently active, by category, search, create)
- Wiki page (by category, search, by problem wizard?, create)
- Tutorials page (recommended, by category, search, create)
- About page
- Privacy policy? Terms of use? (also what do I need to do for GDPR? 🤔)

### Workspace

- Description (Fabric editor) and tags
- Test case list
- Test run result history
- Test run performance profiles (React-Vis)
- Code editor (Monaco/CodeMirror)
- Explanation editor
- Notes editor
- Solution list
- Comments
- Solution viewer
- Solution voting system
- Resizable and draggable panes

### Database

- DB chosen and implemented
- Use something like Sequelize to make it DB agnostic and runnable in various environments

### Test runner

- Judge for test output correctness
- Quick runs for code results using Docker images
- Precise and deterministic performance profiles done on submission

### Code performance profiler

- For ranking user's submissions (by execution time, memory usage, etc.)
- Code will live in an external repo

### User Management

- Create user UI
- Manage user UI (rename, change avatar, change password, delete, etc.)
- Login UI
- View stats, progress, etc. UI
- Service (use Passport?)
- SSO

### Notifcations

- Backend service
- UI to view them
- Email service

### Wiki

- Documents explaining concepts related to programming
- Page create/edit UI
- Save (merge diff to avoid conflicts)
- Page history UI
- Page templates/structure (overview, history, examples, etc.)
- Widget for embedding a task solution on a page
- Comments
- Privileges given based on user's score

### Chat

- External service preferable, though may be better to build from scratch with Fabric UI (but more work 😱)
- Public and private chat rooms

### Forum

- Create, edit, comment, blah, blah, blah

### Programming Tutorials

- Guided journey through specific sets of tasks
- Prompts, hints and explanations along the way
- UI for users to create their own tutorials
- Page to view list of tutorials
- Links to tutorials on wiki pages

### Dev admin

- Docs to aid development (on the repo's wiki)
- CONTRIBUTING.md, etc.
- Disable pushes to master, only use PRs, use issues, etc.

### Dev tools

- Hot-module reloading
- Test framework
- Linter
- Test coverage
- Commit hooks (run tests, lint, etc.)
- Dev tool integration (React, GraphQL, etc.)

### Misc tech

- React for UI (using AtlasKit components where possible)
- GraphQL for server communication/client state
- Server-side rendering
- Async modules

### Tech debt clean-up

- Tidy up code
- 100% test coverage
- Design review
