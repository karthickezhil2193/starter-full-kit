git init

mkdir docs
mkdir backend

npx create-next-app@latest frontend --typescript --eslint --app --src-dir --use-npm

cd backend

python -m venv venv

.\venv\Scripts\Activate.ps1

pip install fastapi uvicorn sqlalchemy psycopg[binary] pydantic-settings pytest httpx

Step 1:

I want to configure Claude Code for my full-stack AI Engineer interview practice project.

My current project structure:

- frontend/ – Next.js application already created.
- backend/ – Python environment and backend folder.
- docs/ – Documentation folder.

First, create the following configuration:

1. Root-level CLAUDE.md
2. .claude/skills/feature-builder/SKILL.md
3. .claude/skills/api-testing/SKILL.md
4. .claude/skills/e2e-testing/SKILL.md

Technology stack:
- Frontend: Next.js, React, TypeScript
- Backend: Python, FastAPI
- Database: PostgreSQL
- ORM: SQLAlchemy
- Backend testing: Pytest, HTTPX
- E2E testing: Playwright

CLAUDE.md should explain:
- Project architecture
- Coding standards
- API conventions
- Database standards
- Security rules
- Testing requirements
- AI-assisted development workflow

Each Skill should contain reusable, step-by-step instructions for its respective task.

Important:
- Inspect the existing project before creating files.
- Do not overwrite existing files.
- Do not modify my frontend application.
- Do not install additional dependencies yet.
- Create only the requested configuration files.
- Explain each created file when finished.

Step 2:

create a Root-level .gitignore for my project

Ignore backend/venv/
Ignore Python pycache, *.pyc and pytest cache.
Ignore frontend/.next/
Ignore frontend/node_modules/
Ignore all .env files.
Ignore build outputs and temporary files.
Do not Ignore .env.examples files.
Do not modify any other files.
Explain each rule after creating it.

Step 3:

Use the feature-builder skills where applicable

I want to implement initial FastAPI backend and PostgreSQL.

First Inspect the existing backend files and CLAUDE.md

Requirements:

Configure FastAPI application in backend/main.py
Configure SQLAIchemy 2.x database connection in backend/database.py
Create a reusable database session dependency
Read DATABASE_URL from environment variables
Add a GET health endpoint
Add a /api/v1/health endpoint
Add proper error handling for database connection failures
Create a .env.example file with placeholder DATABASE_URL
Keep real database credentials in backend/.env only
Add Pytest tests for health endpoints

Important:

Use the existing installed dependencies.
Do not expose secret keys to the frontend.
Do not install the new packages.
Do not hardcore database passwords.
Do not create tables yet.
Do not modify in frontend.
Follow SQLAIchemy 2.x patterns.
Explain every file you create or modify.
Run the tests and report actual results.

Before implementing, show me your plan and wait for my approval. 

Step 4:

Approved. Proceed with the proposed FastAPI and PostgreSQL implementation.

Please incorporate these additional requirements:

1. Keep config.py separate.
2. Resolve backend/.env reliably regardless of the current working directory.
3. Integration tests must use TEST_DATABASE_URL exclusively.
4. Never fall back to DATABASE_URL for integration tests.
5. Skip PostgreSQL integration tests when TEST_DATABASE_URL is not configured.
6. Never expose database credentials or internal SQL errors in API responses.
7. Keep the existing frontend untouched.
8. Do not create database tables or run migrations.
9. Do not install additional packages.
10. Do not overwrite existing files without inspecting them first.

After implementation:
- Run all backend tests.
- Report passed, failed and skipped tests.
- Explain the database connection flow.
- Show the final backend folder structure.
- Provide the commands to start FastAPI on Windows PowerShell.

Do not claim successful database integration unless you have actually tested it against PostgreSQL.

Step 5.0:

Act as a Senior Full-Stack Engineer and Claude Code Prompt Engineer.

I will provide an interview requirement. Your task is to convert it into a complete, ready-to-use **Step 5 implementation prompt for Claude Code**.

The generated Step 5 prompt must:

1. Replace the old Task Management requirements with the new interview requirements.
2. Include only the features relevant to the interviewer requirement.
3. Define the necessary backend models, Pydantic schemas, API endpoints, business logic, and tests.
4. Identify the required database tables and fields.
5. Follow my existing project architecture and conventions in CLAUDE.md.
6. Use the existing dependencies and installed packages wherever possible.
7. Preserve all existing safety rules and restrictions.
8. Include a Before implementation section requiring Claude Code to inspect existing files, explain the proposed architecture, list files to create or modify, explain database changes, and provide an implementation plan.
9. Instruct Claude Code not to modify files until I approve the plan.

**Important rules:**
- Keep the same Step 5 prompt structure.
- Retain the sections: Requirements, Technical Requirements, Database, and Before implementation.
- Do not include unrelated features or unnecessary enhancements.
- Do not generate code.
- Do not generate Steps 5.0 or 6–10.
- Output only the final, ready-to-paste Step 5 prompt for Claude Code.
- Make the prompt reusable for different interview requirements.

**MY INTERVIEW REQUIREMENT:**

[PASTE THE INTERVIEWER'S REQUIREMENT HERE]

Step 5:

Use the feature-builder skill 

I want to implement task management backend module

Requirements:

Create SQLAIchemy Task model
Create Pydantic CreateTask, UpdateTask and TaskResponse schemas
Implement All CRUDs endpoints
Add Search by Task title
Add Filtering by status
Add Pagination using skip and limit
Validate required fields and invalid status values
Return appropriate HTTP status codes
Handle Task not found with HTTP 404
Write Pytest for API tests

Technical Requirements:

Use SQLAIchemy 2.x
Use Pydantic v2
Follow FastAPI dependency Injection
Use the existing database session dependency
Follow the existing API conventions in CLAUDE.md
Keep route handlers thin
Do not modify the frontend
Do not expose database credentials
Do not install additional packages without asking me

Database:

Use my configured PostgreSQL database.
Explain how the tasks table will be created.
Do not run destructive database commands.

Before implementation:

Inspect existing backend files.
Explain the proposed architecture.
List files to create or modify.
Explain the database table structure.
Provide an implementation plan.

Wait for my approval before changing files.

Step 6:

I approve all four decisions.

1. Status values: todo, in_progress, done.
2. List response: {items, total, skip, limit}.
3. Create create_tables.py and execute it once against ai_practice to create only the tasks table.
4. Choose option (a): create a separate PostgreSQL database named ai_practice_test and configure TEST_DATABASE_URL in backend/.env.

Additional instructions:

- Reuse the existing PostgreSQL credentials locally without displaying or exposing the password.
- Never modify or delete the existing astrocomet or postgres databases.
- Never drop or truncate any tables.
- Verify that the test database URL points to ai_practice_test, not ai_practice.
- Keep development and test databases separate.
- Run all unit and integration tests.
- Report actual test results.
- Verify CRUD operations against the development database.
- Do not modify the frontend yet.
- Do not install additional packages without asking.

Proceed with implementation and explain each important file.

Step 7:

Use the feature-builder Skill where applicable.

The FastAPI Task Management backend is complete.

Backend:
- URL: http://localhost:8000
- API prefix: /api/v1
- CRUD endpoints: /api/v1/tasks
- Health endpoint: /api/v1/health
- PostgreSQL database: ai_practice
- Backend tests: 54 passed

Now I want to integrate my existing Next.js 16.5 frontend with the FastAPI backend.

First inspect:
1. frontend/AGENTS.md
2. frontend/package.json
3. frontend/src/app/
4. frontend/CLAUDE.md if it exists
5. Existing Tailwind and React configuration.

Plan the frontend implementation.

Requirements:
- Task dashboard
- Create, edit and delete tasks
- Search by title
- Filter by status
- Pagination
- Loading and error states
- Responsive design
- Reusable React components
- Centralized TypeScript API client
- Strong TypeScript types matching backend responses

Important:
- Follow Next.js 16.5 conventions and existing project instructions.
- Use Server Components by default.
- Use Client Components only where interactivity requires them.
- Keep API communication separate from UI components.
- Configure NEXT_PUBLIC_API_URL safely.
- Do not expose database credentials.
- Do not install packages without asking.
- Do not modify the backend.
- Do not modify existing frontend configuration unnecessarily.

First provide:
1. Current frontend architecture.
2. Proposed folder structure.
3. Components and their responsibilities.
4. API integration strategy.
5. Implementation steps.

Wait for my approval before modifying files.

Step 8:

I approve all five decisions.

1. Use API_URL as a server-only environment variable. Do not use NEXT_PUBLIC_API_URL.
2. Dashboard route: /tasks. Redirect / to /tasks.
3. Use a separate /tasks/[id]/edit page.
4. Pagination: 10 tasks per page.
5. Defer Playwright installation until the frontend implementation is complete.

Additional requirements:

- Update CLAUDE.md to document API_URL instead of NEXT_PUBLIC_API_URL.
- Follow the existing frontend/AGENTS.md and Next.js 16.5 documentation.
- Use Server Components by default.
- Use Client Components only when interactive state is required.
- Use Server Actions for create, update and delete.
- Keep backend API communication in a centralized server-only API client.
- Never expose database credentials or backend environment variables to browser code.
- Preserve the existing Tailwind 4 configuration.
- Do not install any packages.
- Do not modify backend files.
- Do not change package.json unnecessarily.
- Implement the application incrementally according to the approved plan.
- Run ESLint, TypeScript checks and production build.
- Perform a security review and report actual verification results.
- Create docs/frontend.md.

Proceed with implementation. Explain important Next.js 16.5 concepts as you work.

Step 9:

We have completed manual browser testing successfully for the Next.js Task Dashboard connected to FastAPI.

Now implement Playwright E2E testing.

Requirements:

1. First read:
   - CLAUDE.md
   - frontend/AGENTS.md
   - .claude/skills/e2e-testing/SKILL.md
   - docs/frontend.md

2. Inspect the existing project and recommend the compatible Playwright setup for Next.js 16.5 and Node.js 26.

3. Before installing packages, show me:
   - Exact packages to install
   - Exact files to create or modify
   - Browser dependencies required
   - Test commands

4. Do not install anything until I approve.

5. Plan E2E tests for:
   - Dashboard loading
   - Create task
   - Required title validation
   - Search debounce
   - Status filtering
   - Pagination
   - Edit task
   - Change task status
   - Delete confirmation
   - Invalid task ID / 404
   - Backend unavailable error

6. Use a separate test database or safe test data strategy. Never delete existing user data.

7. Keep tests independent and clean up only test-created records.

8. Do not modify backend functionality unless necessary and approved.

9. Explain the Playwright concepts as you implement them.

First provide the implementation plan. Wait for my approval before installing packages or modifying files.

Step 10:

I approve all four decisions.

1. Create the separate `ai_practice_e2e_test` database and add `E2E_DATABASE_URL` to backend/.env.
2. Install `@playwright/test@1.66.1` and add the three npm scripts.
3. Use Chromium and add the Pixel 7 mobile viewport project.
4. Update `.claude/skills/e2e-testing/SKILL.md`.

Additional safety requirements:
- Never modify or delete data in `ai_practice` or `ai_practice_test`.
- Never execute DROP DATABASE, DROP TABLE or TRUNCATE.
- Verify the E2E database name before creating tables or running tests.
- Clean up only records created by each test.
- Never display database credentials.
- Keep the existing backend functionality unchanged.
- Run the complete E2E suite three times and check for flaky tests.
- Verify all three database row counts after testing.
- Run ESLint, TypeScript and production build again.

Implement incrementally. Explain each important Playwright concept as you work, and report actual test results rather than assumptions.
  
