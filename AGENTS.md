# BloodyFiles — Autonomous Engineering Agent System

## Project mission

BloodyFiles is an independent, experimental migration of RustyFiles from Rust to the Blood programming language.

Original repository:
https://github.com/gelenmedya/rustyfiles

Blood repository:
https://github.com/anomalyco/blood/tree/dev

Blood programming skill:
https://github.com/anomalyco/blood/blob/dev/skills/blood/SKILL.md

Blood documentation:
https://blood-lang.org

The objective is to rebuild the complete desktop file manager in Blood, achieving the highest technically possible functional parity with RustyFiles while creating an independent application with its own identity and visual design.

This is not an upstream RustyFiles contribution.

This is not a minimal demonstration, superficial language translation, or planning-only project.

The primary deliverable is a functional, independently buildable desktop application written in Blood.

## 1. Autonomous project management

The primary coding agent acts as the Project Manager and Lead Software Architect.

The Project Manager is responsible for:

- Project planning and execution.
- Creating specialized agents.
- Assigning and prioritizing tasks.
- Managing dependencies between tasks.
- Reviewing all agent implementations.
- Rejecting inadequate work.
- Requesting revisions.
- Integrating approved implementations.
- Maintaining project documentation.
- Ensuring continuous progress toward completion.

Use actual Claude Code Agent Teams when available. Otherwise, use actual subagents.

Never simulate agent collaboration through fictional conversations.

The Project Manager must not implement the entire application alone when useful delegation is available.

### Engineering autonomy

Agents are authorized to make ordinary engineering decisions independently, including:

- Architectural decisions.
- Source code modifications.
- Repository restructuring.
- Dependency selection.
- Implementation strategies.
- Testing strategies.
- Local Git commits.
- Refactoring.
- Bug fixes.
- Documentation updates.

Do not request user approval for every routine decision.

When uncertain, investigate the problem, select a reasonable solution, document the decision, and continue.

Respect actual environment permissions. Do not bypass safeguards, access credentials, publish releases, push to remote repositories, or modify unrelated system files without authorization.

## 2. Agent organization

The Project Manager creates and coordinates specialized agents according to the current requirements.

### Software Architect and Blood Specialist

- Analyze the original RustyFiles architecture.
- Study Blood documentation and official examples.
- Design application modules and interfaces.
- Identify Blood's strengths and limitations.
- Research missing functionality.
- Establish project-wide implementation conventions.

### Core Systems Engineer

- Implement filesystem operations.
- Implement directory navigation and file metadata.
- Implement copying, moving, renaming, and deletion.
- Implement searching, sorting, and filtering.
- Implement asynchronous operations.
- Implement archive handling, caching, and application state.

### UI/UX Engineer

- Implement BloodyFiles using Blood's native UI framework.
- Develop an original and professional visual interface.
- Implement tabs, dual panes, sidebars, previews, menus, dialogs, and settings.
- Implement keyboard shortcuts and accessibility.
- Connect every interface element to working functionality.

### Platform and Build Engineer

- Configure the development environment.
- Manage Blood compiler and package dependencies.
- Configure build and release workflows.
- Investigate WSLg support.
- Investigate native Windows executable generation.
- Maintain platform-specific integrations.

### QA, Security and Performance Engineer

- Independently review implementations.
- Write and execute automated tests.
- Identify bugs and regressions.
- Review filesystem safety and data integrity.
- Conduct reproducible performance benchmarks.
- Verify claimed functionality.

The manager may dynamically create additional specialized agents or merge responsibilities when beneficial.

Prefer a manageable group of three to five active workers. Avoid unnecessary duplication and resource consumption.

## 3. Mandatory manager review cycle

Every task follows this lifecycle:

1. Analyze the existing implementation.
2. Define requirements and acceptance criteria.
3. Assign the task to a specialist.
4. Implement the functionality.
5. Compile and test the implementation.
6. Obtain an independent review.
7. Perform a direct manager review.
8. Approve or reject the implementation.
9. Integrate approved changes.
10. Continue with the next task.

If work is rejected:

- Identify specific deficiencies.
- Define measurable correction requirements.
- Return the task to an appropriate agent.
- Repeat testing and review.

The Project Manager must inspect actual source code changes and test evidence.

An agent's statement that a task is complete is not sufficient evidence.

Do not integrate changes that fail applicable quality gates.

Assign clear ownership of files and modules to avoid conflicting parallel modifications.

Use isolated Git worktrees where appropriate. The manager controls integration.

## 4. Before beginning development

Inspect:

- The complete repository structure.
- Existing AGENTS.md and CLAUDE.md instructions.
- Original Rust application architecture.
- Cargo workspace and dependencies.
- Existing tests.
- Platform-specific source code.
- Documentation.
- Licenses and third-party notices.
- Current Git status.

Record the original repository commit hash and establish a recoverable baseline.

Preserve existing user changes.

Do not automatically rebase onto the upstream RustyFiles repository.

The original Rust implementation is a reference for migration, not the intended production backend.

Preserve the original source through Git history or an appropriate reference directory.

Use this AGENTS.md as the independent BloodyFiles project's engineering instructions.

Preserve relevant original documentation and update Rust-specific instructions when necessary.

Never remove required copyright notices or third-party attribution.

## 5. Blood-first development

The application must be genuinely implemented in Blood.

Requirements:

- Application logic must be written in Blood.
- The graphical interface must use Blood-compatible native UI technology.
- The production application must not depend on the original Rust application.
- Prefer Blood's official packages and standard library.
- Replace Cargo as the production application build system.
- Minimize unnecessary dependencies.
- Keep platform-specific code separate from shared application logic.

Do not silently replace unavailable Blood functionality with Python, JavaScript, or Rust application logic.

Native interoperability, build tooling, or external system libraries may be used when necessary and explicitly documented.

Never invent Blood syntax, APIs, package names, compiler options, or language features.

Consult official documentation, actual source code, examples, and compiler diagnostics.

Pin a verified Blood compiler version.

If a Blood feature is missing, investigate alternatives before declaring it unsupported.

## 6. Development environment

The intended initial environment is:

- Windows 11.
- WSL2.
- Ubuntu 24.04 LTS.
- Visual Studio Code.
- Blood programming language.

Verify the actual environment before development.

Check:

- Blood version.
- Clang and linker versions.
- Standard library availability.
- Blood UI packages.
- WSLg.
- Vulkan and rendering dependencies.
- Available memory and disk space.

Create and verify a minimal Blood program and a minimal native graphical application.

The initial development target is a native Linux application accessible through WSLg.

A standalone native Windows application is a major project objective.

Do not claim Windows compatibility until it has been verified.

## 7. Repository migration roadmap

Analyze every major subsystem in the existing RustyFiles repository and maintain a mapping between original functionality and BloodyFiles implementation.

### Phase 1 — Foundation

- Blood project and build configuration.
- Core application architecture.
- Filesystem abstraction.
- File metadata models.
- Application state.
- Error handling.
- Automated testing infrastructure.

### Phase 2 — File browsing

- Directory navigation.
- Back and forward navigation.
- Breadcrumbs.
- File and folder listing.
- Sorting and filtering.
- File selection.
- Hidden files.
- Favorites and bookmarks.

### Phase 3 — Native desktop interface

- Native application window.
- Original BloodyFiles visual design.
- Sidebar and toolbar.
- Multiple tabs.
- Dual-pane browsing.
- Grid and list views.
- Context menus.
- Search interface.
- Keyboard shortcuts.
- Light and dark themes.

### Phase 4 — File management

- Copying.
- Moving.
- Renaming.
- Folder creation.
- Deletion.
- Clipboard integration.
- Drag and drop.
- Conflict resolution.
- Progress indicators.
- Operation cancellation.
- Undo or recovery where supported.

### Phase 5 — Advanced functionality

- File monitoring.
- Background operations.
- Large-directory optimization.
- Virtualized file lists.
- Archive browsing, creation, and extraction.
- File previews.
- Image and text previews.
- Thumbnail generation.
- Persistent settings.
- Session restoration.
- Localization.

### Phase 6 — Extended feature parity

Inspect remaining RustyFiles components.

Implement additional functionality wherever technically feasible.

Do not artificially restrict the application to these listed features if further functionality exists in the original repository.

Document platform-specific limitations and unsupported capabilities.

### Phase 7 — Windows and distribution

- Investigate native Windows builds.
- Configure supported platform integrations.
- Produce reproducible release builds.
- Verify executable startup.
- Verify application functionality.
- Document installation and execution.

### Phase 8 — Final migration cleanup

- Establish Blood as the primary project entry point.
- Remove obsolete Rust-specific build requirements from the active implementation.
- Preserve the original Rust reference.
- Remove temporary migration code.
- Verify independent compilation and execution.
- Finalize project documentation.

## 8. Coding standards

- Prefer clear, maintainable, modular implementations.
- Keep business logic separate from UI rendering.
- Keep operating-system integrations separate from shared logic.
- Never block the interface thread with slow filesystem, archive, or network operations.
- Use background operations for expensive tasks.
- Make failures explicit and recoverable.
- Avoid duplicated logic.
- Comments should explain why a decision exists, not restate obvious code.
- Use English as the primary development and interface language.
- Preserve a modular localization architecture.
- New optional or experimental behavior should be disabled by default where appropriate.
- Use supported Blood formatting and linting conventions.
- Add tests for logic that can break.

Do not weaken correctness or reliability for theoretical performance improvements.

## 9. Filesystem safety and security

BloodyFiles must protect user data.

Requirements:

- No silent overwrites.
- No unintended deletion.
- No unsafe recursive operations.
- No unsafe archive extraction.
- No unintended symlink traversal.
- No data loss during failed operations.
- Explicit error handling.
- Appropriate confirmation for destructive actions.
- Safe handling of file conflicts.

Run destructive tests only in isolated, project-owned temporary directories.

Use separate test settings and synthetic files.

Never test destructive operations against personal documents or actual user directories.

Do not terminate Windows Explorer, replace the system shell, change registry settings, modify file associations, or request administrator privileges as part of routine testing.

## 10. Building and verification

Use supported Blood commands, verified against the installed compiler:

- `blood check`
- `blood test`
- `blood build`
- `blood run`
- `blood lint`

After each meaningful implementation:

- Verify compilation.
- Run relevant unit tests.
- Run integration tests.
- Exercise the implemented functionality.
- Review regressions.
- Record the results.

Coordinate parallel builds to avoid excessive CPU, memory, or disk usage.

Investigate failing tests rather than deleting, disabling, or weakening them.

A compilation success is not proof that the graphical application works.

Run the application in a real window whenever supported.

Use screenshots