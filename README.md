# feedback.io

feedback.io helps people ask trusted friends and peers for candid, private
feedback. People can invite someone they know or ask for a recommendation.

## Project status

The project is in planning, with two tracks running in parallel.

- **[Paid MVP](docs/build-plan.md)** — launch a simple exchange in one
  community and see whether people pay, respond and come back.
- **[Character analysis](docs/character-feedback.md)** — design the richer
  writing experience and test what it adds against the plain MVP.

Both versions share the same network, payment flow and private inbox. The
application stack, setup commands and test commands will be documented here
as they are introduced.

## Getting started

```sh
git clone https://github.com/surajm72/feedback_io.git
cd feedback_io
```

No application dependencies or build tools are required yet.

## Repository conventions

- Follow `.editorconfig` for indentation, whitespace, and line endings.
- Keep credentials and local environment files out of Git. When configuration is
  introduced, document it in `.env.example` using placeholder values.
- Commit dependency lockfiles when package tooling is added.
- Update this README with setup, development, and verification commands as the
  application takes shape.
