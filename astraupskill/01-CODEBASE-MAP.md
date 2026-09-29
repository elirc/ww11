# Map protocol CRUD

The activation route calls protocolService. The service lists versions, asks protocolRules to validate the target, calls repository.activate, and records an audit. The repository retires only sibling active versions.

The pure rule is the state boundary; the repository is the persistence mutation. A rejected ACTIVE target never reaches either side effect.

Trace route, session, service, rule, repository, audit. Links: [route](../src/app/api/protocol-versions/[versionId]/activate/route.ts), [service](../src/services/protocolService.ts), [rules](../src/lib/domain/protocolRules.ts).

Map prompt: identify which function can mutate siblings and which pure function can stop it.

Protocol service owns orchestration, protocolRules owns pure transition legality, repository owns sibling status mutation, and auditService records the actor. This separation lets a unit harness exercise the important branches without pretending to be a database. A useful review table lists target status, rule outcome, repository calls, audit calls, and response. This reveals where a side effect would leak. This map also explains why participants remain pinned to their original protocol after activation.
