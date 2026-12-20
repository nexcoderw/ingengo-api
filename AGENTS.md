# Mandatory Ingengo API instructions

Before editing anything in `nexcoderw/ingengo-api`, read both [Git and PR rules](.agents/git.md)
and [security and verification rules](.agents/security.md). Apply them to every change,
including documentation, rule updates and review fixes. Do not rely on automatic discovery.

1. Inspect local status, tracking branch, unpushed work and relevant files. Give the
   pre-edit branch report required by the Git rules. Preserve unrelated work.
2. Agents may inspect, edit in scope and review diffs using read-only Git. Humans run
   installs, formatting, linting, type checks, tests, builds, servers, containers, Prisma,
   database operations, CI, deployments and all Git writes. Never invoke these indirectly
   or edit lockfiles by hand.
3. Follow the owning NestJS module. Keep request handling in controllers, business rules
   in services and database access behind existing providers. Use typed contracts and
   executable Swagger metadata. Keep setup in README. This API owns `prisma/schema.prisma`
   and `prisma/migrations/`. Review client compatibility whenever contracts change.
4. Review the final diff against both rule files. Report gaps, assumptions and actual
   checks. Provide exact human commands, one commit per file and the full PR handoff
   directly in the response. Pending verification requires a draft.
