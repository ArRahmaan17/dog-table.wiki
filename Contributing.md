# Contributing

Thanks for considering a contribution to Dog Table.

## Ways to Contribute

- Report bugs
- Suggest features
- Improve demos or docs
- Submit code fixes and enhancements

## Before Opening a Pull Request

1. Check existing issues and pull requests first.
2. Keep changes focused on one concern when possible.
3. Update docs when behavior or public APIs change.
4. Update `CHANGELOG.md` for notable user-facing changes.

## Local Workflow

```bash
npm install
npm test
```

The build writes publishable assets to `dist/`. Source changes should be made in `src/`.

## Documentation Expectations

- Keep `README.md` short and onboarding-focused.
- Put deeper guides and references in the wiki markdown files under `wiki/`.
- When package entry points change, update both README and wiki pages.

## Pull Request Notes

- Include a short summary of the problem and solution.
- Mention any behavior changes, migration notes, or docs updates.
- Add or update demos when the feature is user-facing.

## Code Style

- Use the existing project structure and naming patterns.
- Prefer small, readable modules over large mixed-responsibility files.
- Keep browser-facing APIs simple and framework-agnostic.
