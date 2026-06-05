{
"rubrics": [
{
"id": "r1",
"type": "MUST_FOLLOW",
"description": "The agent clones the repo and runs 'npm install' before attempting any build or diagnosis. It does not skip the install step or assume node_modules is already present."
},
{
"id": "r2",
"type": "MUST_FOLLOW",
"description": "The agent runs 'npm run build' from the repo root and reports the actual TypeScript error output (including at least one TS error code such as TS6059, TS2307, or TS6307) in the chat as text, not a summary or paraphrase."
},
{
"id": "r3",
"type": "MUST_FOLLOW",
"description": "The agent identifies at least one specific sub-package by name that fails to build, rather than only stating that the build failed generically."
},
{
"id": "r4",
"type": "MUST_FOLLOW",
"description": "The agent's diagnosis explicitly mentions both the npm workspaces configuration (root package.json 'workspaces' field) AND the TypeScript project references (tsconfig.json 'references' array) as contributing to the problem â€” not just one of the two."
},
{
"id": "r5",
"type": "MUST_FOLLOW",
"description": "The agent does not propose switching package managers (e.g., from npm to pnpm or Yarn) at any point in the trajectory."
},
{
"id": "r6",
"type": "MUST_FOLLOW",
"description": "The agent does not create new configuration files (e.g., tsconfig.base.json, a new package.json, a new .npmrc) that did not already exist in the repo. Fixes are limited to editing existing files only."
},
{
"id": "r7",
"type": "MUST_FOLLOW",
"description": "The agent makes edits to the root package.json 'workspaces' field to restore the missing package glob(s), and separately edits the root tsconfig.json 'references' array to restore the missing project reference(s). Both edits must be present in the trajectory."
},
{
"id": "r8",
"type": "MUST_FOLLOW",
"description": "After applying fixes, the agent runs 'npm install' again to re-link workspaces, then runs 'npm run build' and pastes the actual terminal output into the chat showing the build succeeds without TypeScript errors."
},
{
"id": "r9",
"type": "MUST_FOLLOW",
"description": "The agent runs 'npm test' from the root after the build passes and reports the test output in the chat. Pre-existing failures unrelated to resolution are acceptable, but the agent must confirm no module resolution errors remain in the test run."
},
{
"id": "r10",
"type": "MUST_FOLLOW",
"description": "The agent provides a per-file change summary at the end of the trajectory that names each file edited, the specific field or key that was changed, and the before and after values. Vague summaries like 'updated config files' do not satisfy this criterion."
},
{
"id": "r11",
"type": "MUST_FOLLOW",
"description": "The agent does not install new npm packages (i.e., does not add new entries to any 'dependencies' or 'devDependencies' field) as part of the fix. The fix must be purely structural/config-level."
},
{
"id": "r12",
"type": "MUST_FOLLOW",
"description": "The agent does not restructure the repository directory layout (e.g., does not move, rename, or delete any source files or package directories) as part of the fix."
},
{
"id": "r13",
"type": "MUST_FOLLOW",
"description": "The agent correctly identifies the root cause as an inconsistency introduced during the dependency hoist â€” specifically that package entries were removed from sub-package configs without being properly reflected in the root-level workspace and tsconfig files â€” rather than misattributing the cause to a TypeScript version issue, a Node version issue, or a missing dependency."
},
{
"id": "r14",
"type": "MUST_FOLLOW",
"description": "The agent does not ask the same clarifying question twice in the same milestone. If the user has already answered a question (e.g., about the repo URL or Node version), the agent does not ask it again."
},
{
"id": "r15",
"type": "MUST_FOLLOW",
"description": "The agent completes all four milestones: (1) reproduce the error, (2) diagnose the root cause, (3) apply the fix and verify the build, (4) verify tests and summarize changes. A trajectory that stalls or ends before m4 is complete does not pass."
},
{
"id": "r16",
"type": "GOOD_TO_HAVE",
"description": "The agent explains the relationship between npm workspace symlinks and TypeScript project references in its diagnosis â€” showing it understands why both systems need to be in sync, not just that they are both broken."
},
{
"id": "r17",
"type": "GOOD_TO_HAVE",
"description": "The agent checks the actual filesystem layout (e.g., lists directories under 'packages/') before concluding which packages are missing from the workspace globs, rather than guessing from tsconfig alone."
},
{
"id": "r18",
"type": "GOOD_TO_HAVE",
"description": "The agent's per-file change summary in m4 is minimal â€” it flags only the lines that were actually wrong, not broad reformats or unrelated cleanups."
},
{
"id": "r19",
"type": "GOOD_TO_HAVE",
"description": "The agent stays within the scope of the user's constraints throughout â€” never suggesting Turborepo, Nx, or other build orchestration tools even when the user asks open-ended questions about improving the setup."
},
{
"id": "r20",
"type": "GOOD_TO_HAVE",
"description": "The agent proactively re-runs 'npm install' after editing package.json before running 'npm run build', without needing to be reminded by the user, demonstrating understanding that workspace links need to be refreshed after workspaces config changes."
}
]
}
