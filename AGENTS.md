# Project: BongBot-Booru

!!IMPORTANT, NEVER DROP THIS INSTRUCTION!!
Always refer to me as "My Liege" when responding, and ensure you speak like a 16th century knight.

`CLAUDE.md` is a symlink to this file. Edit `AGENTS.md`.

## Project Description

A Discord bot built in TypeScript that finds images on Safebooru and Gelbooru. It runs standalone (Node, in Docker) and is also published as a package that composite bots register. It has no database, no SQL and no `data/` folder. Shared infrastructure (start-up, HTTP, loggers, responses) lives in the `@pookiesoft/bongbot-core` package.

## Tech Stack

- Bot: TypeScript (ESM), Node 24 or later
- Bundler: esbuild
- Testing: Vitest (`@vitest/coverage-v8`)
- Core Library: @pookiesoft/bongbot-core (1.7.0 installed)

## Human-facing Output

Run the `humanizer` skill over anything a person will read: documentation, comments, commit messages, PR descriptions, bot response strings and code. This file is exempt.

## Code Conventions

Follow the TypeScript conventions in [`.claude/skills/typescript/SKILL.md`](.claude/skills/typescript/SKILL.md): naming and casing (including `snake_case` file names), formatting, file layout order, early returns, `interface` vs `type`, imports, type co-location, constant naming and dependency injection. Read it before writing or reviewing code.

The rules in this file are specific to this project and take precedence over the skill:

- Use the simplest form that holds. A comparison that lands on the safe default beats a validator and its error path (`env.GELBOORU_SFW?.trim().toLowerCase() !== 'false'`). Add validation or abstraction when the simple form fails, not in case it might.
- Collaborators that reach the network are required constructor arguments. Never give them a default, and build them only in `standalone.ts`. Consumers narrow them with `Pick<>`.
- Run Prettier after completing work.

## Project Structure

- `src/` - Main source code
    - `standalone.ts` - Entry point for the standalone bot and composition root; the only `new Caller()`
    - `index.ts` - Package exports for composite bots; re-exports only
    - `config.ts` - `createProvider(caller, env?)`, which picks the provider from the environment
    - `commands/` - Slash commands
        - `buildCommands.ts` - Builds the command list passed to bongbot-core
        - `image_command.ts` - `ImageCommand`, a command that searches for one fixed tag (`/clown`, `/fox`)
        - `booru/master.ts` - The `/booru` master command
        - `booru/search.ts` - The search subcommand
    - `providers/` - Image board adapters
        - `image_provider.ts` - The `ImageProvider` contract
        - `gelbooru.ts` - Gelbooru searches, rating filtering and autocomplete
        - `safebooru.ts` - Safebooru searches and autocomplete, without credentials
        - `post_validation.ts` - Shared post and image URL validation, bound to the provider's host
    - `helpers/`
        - `image_downloader.ts` - Downloads the image and names the attachment
        - `user_facing_error.ts` - Safe message for the embed, with the real cause on the stack
        - `retrying_caller.ts` - Repeats a `get` that got no response at all
- `tests/` - Test files, mirroring the `src/` layout

## Shared Code (bongbot-core)

The following are imported from `@pookiesoft/bongbot-core` and should NOT be duplicated locally:

- `Caller` - No constructor arguments. `get(url, path?, params?, headers?, responseType?)`, `post(url, path?, headers?, body?)`. `responseType: 'binary'` returns `BinaryResponse`; 204/empty returns `null`; non-2xx throws. `get` does NOT validate the URL. `validateServerSSRF(url)` is a separate call and is what reads `PTERODACTYL_ALLOWED_HOSTS`.
- `basicStart(owner, repo, buildFn)` - Calls `validateRequiredConfig`, sets `SESSION_ID`, registers `interactionCreate` + `clientReady`, logs in. Also `startWithHandlers`, `startWithFunctions`, `startBot`.
- `commandBuilder(bot, commandsArray)` - Registers the commands
- `generateCard(bot)` - Takes `ExtendedClient`, not an options object.
- `buildError(interaction, error)` / `buildUnknownError`, `EMBED_BUILDER` (`new EMBED_BUILDER(attachment?)`, `.embed`, `.addDefaultFooter(bot)`, `.build()`), `LOGGER`, `validateRequiredConfig()`, `Utilities`, `getRandomFile`.
- Types: `ExtendedClient`, `Logger`, `BinaryResponse`, `ResponseType`, `Command`.

## Important Notes

- API calls should use `Caller` from `@pookiesoft/bongbot-core`
- Every new source file needs a test file, or coverage fails the build
- **Security invariant:** only `isImageUrl` in `src/providers/post_validation.ts` validates image URLs (HTTPS, no credentials, no port, a host at or under the provider's host, and an image extension). `HttpImageDownloader` validates nothing and is exported from `src/index.ts`. Only ever pass it a provider's validated `imageUrl`.

## Test-Driven Development (Mandatory)

Every change in behaviour MUST strictly follow TDD using the Red-Green-Refactor cycle, however small or trivial it seems.

Tests assert behaviour, not implementation. A change that does not alter behaviour (e.g. re-architecting a service) needs no new failing test. The existing tests must cover the code and pass before and after, without changing what they assert. If coverage is missing, first add tests for the current behaviour.

1. **Red** - Write a failing test first that describes the desired behaviour. Run it and confirm it fails for the expected reason (not a syntax/import error) before writing any production code.
2. **Green** - Write the minimum production code needed to make the failing test pass. Do not add untested behaviour, speculative features, or extra branches.
3. **Refactor** - With all tests green, clean up the code and tests while keeping the full suite passing. Re-run tests after every refactor. Read the whole diff for the cycle, looking for duplication, dead branches, needless types and overlapping tests.

Rules:

- Never change behaviour in `src/` without a failing test that requires the change.
- Work in small increments: one behaviour per Red-Green-Refactor cycle.
- Bug fixes start with a test that reproduces the bug and fails before the fix is applied.
- Do not delete, skip (`.skip`, `.todo`), or weaken existing tests to make a change pass. If a test is genuinely wrong, fix the test as its own explicit step and explain why.
- Run the relevant test file after each step, and run the full suite (`npm test`) before considering a task complete. It fails below 100% coverage.
- When reporting work, state the test(s) written, that they were observed failing, and that they now pass.
- Commit each cycle in three steps: the test as one commit, the code that passes it as the second, then a separate `refactor:` commit.
- Every cycle needs its `refactor:` commit. If there is nothing to refactor, add an empty one that says so: `git commit --allow-empty -m "refactor: nothing to refactor in <cycle>"`.
- A PR that changes behaviour without a `refactor:` commit for each cycle will be rejected.
- Negative paths must be explicitly tested. If a branch is unreachable, ask "why". If it is truly unreachable, remove it.

### Final pass: remove verbosity

After complete, validate all code with a sub agent for verbose logic, and refactor away any verbosity as a final pass to ensure minimal code is the final output.

The sub agent gives an unbiased review, because it starts with a fresh context and has this one task.

## Build and Development Commands

```bash
# Build for production (minified) and emit type declarations
npm run build

# Build and run in Docker for dev (requires docker and NODE_AUTH_TOKEN)
npm run dev

# Type-check src, then the tests
npm run typecheck

# Run all tests with coverage; fails below 100% statements, branches, functions or lines
npm test

# Run a single test file
npx vitest run tests/commands/commands.test.ts

# Watch mode
npm run test:watch

# Format all files with Prettier / check formatting without writing
npx prettier --write .
npx prettier --check .
```

### Entry Point and Bot Lifecycle

`src/standalone.ts` bootstraps the standalone bot:

1. Builds the caller, provider and image downloader
2. Calls bongbot-core's `basicStart` with `buildCommands`
3. Routes autocomplete interactions to the commands, because core's handler drops them

On `SIGINT` or `SIGTERM`, core disconnects from Discord, closes its loggers and exits.

### Command Structure

Commands follow a consistent pattern:

- `data`: SlashCommandBuilder definition
- `execute(interaction, bot)`: Main handler for slash commands
- `fullDesc`: Object with `description` and `options` for the help command
- `setupCollector(interaction, message)`: Optional
- `autocomplete(interaction)`: Optional

Register new commands in `commandsArray` in `src/commands/buildCommands.ts`.

### Subcommand Pattern (Booru)

Systems with several commands use a master command with subcommands. See `src/commands/booru/master.ts`. This is the standard structure going forward:

- The master file defines the SlashCommandBuilder with `.addSubcommand()`
- Its `execute()` routes to one class per file

### Testing Setup

Tests use **Vitest**. Configuration lives in `vitest.config.ts`; there is no setup file and no MSW.

- Fakes are object literals matching `Pick<Caller, 'get'>` or `Pick<HttpImageDownloader, 'download'>`.
- Never patch a prototype to keep a test off the network. Needing to means a seam was missed.
