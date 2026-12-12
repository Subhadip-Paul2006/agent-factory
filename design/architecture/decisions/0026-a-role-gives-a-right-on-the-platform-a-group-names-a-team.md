---
status: accepted
date: 2026-12-12
elements: [keycloak, registryApi, restApi, mcpToolsServer, vault, agentChat, assistant, agentCreator, it]
supersedes: null
superseded-by: null
---
# 0026. A role gives a right on the platform, a group names a team of the company

## Context

The Keycloak realm mixes two things under groups. `human-resources` or `sales` are teams of the company: they say
which company tools a creator may use and who an agent is published for. `agent-creators` is a right on the platform:
it shows the assistant and the chat's link to the factory
([ADR 20](0020-publication-groups-listed-in-the-factory-configuration.md)). The only other right in use,
`agent-publisher`, is a realm role ([ADR 8](0008-the-agent-registry-requires-a-keycloak-token.md)).

Nothing tells a platform right from a team: a company that renames its teams may remove `agent-creators`, and
`AGENT_GROUPS` could offer it as a publication group. Rights are also missing or not enforced:

- factory-api accepts the token of any person
  ([ADR 21](0021-the-factory-api-and-the-assistant-s-tools-require-the-person-s-keycloak-token.md)): Marie, who does
  not see the assistant, can still call the factory;
- the IT has no right of its own: it prepares the company tools with the service account that holds
  `agent-publisher`, which may change every agent too, and with a direct access to the vault
  ([ADR 19](0019-the-access-of-a-company-tool-is-kept-in-the-vault-and-given-to-the-agent-at-start.md));
- no one may maintain the platform itself, the assistant first;
- the realm roles `governance` and `resource-owner` exist and nothing reads them.

## Options considered

Where a right lives:

- **Keep platform rights as groups**: no change in the registry or the chat, but rights and teams stay mixed, and
  each new right adds a group the company must not touch.
- **A naming prefix for platform groups (`platform-…`)**: tells them apart by name only; a group is still what the
  company manages.
- **Platform rights as realm roles, teams as groups**: one rule, already the one of `agent-publisher`; the registry,
  the factory and the vault must learn to read a person's roles.

How roles are named:

- **After the people of the vision (`agent-creator`, `it`)**: familiar, but `it` names a department, and "creator"
  names one action among those Paul does.
- **`<entity>-<function>` with creator, owner, manager, publisher**: one pattern, but it mixes a level (manager), a
  link to one object (owner of which agent?) and a kind of account (publisher, a service); no read-only role, and no
  order between the functions.
- **`<entity>-<level>` on the ladder viewer, editor, admin**: the ladder of Kubernetes, Google Cloud or Grafana, each
  level holding the one below; which objects is said apart, by the groups.

## Decision

A **realm role** says what its holder may do on the platform; the platform sets the list. A **group** says which team
of the company a person belongs to, hence on which objects the role applies; the company sets the list.

A person's role is named `<entity>-<level>`. Three entities: an **agent**; a **resource**, what an agent uses and the
IT prepares (a company tool, with its access: secrets and variables); the **platform** itself. Three levels, each
holding the one below:

| Level | Right on the entity |
|---|---|
| `viewer` | See them. |
| `editor` | Create and change them, and what follows from it. |
| `admin` | Every right on them. |

The roles this gives. **Now** is created in the realm and checked by this decision; **later** is only a name kept
for a need that may come, created and checked nowhere:

| | `viewer` | `editor` | `admin` |
|---|---|---|---|
| **agent** | `agent-viewer`, later | `agent-editor`, now | `agent-admin`, later |
| **resource** | `resource-viewer`, later | `resource-editor`, later | `resource-admin`, now |
| **platform** | | | `platform-admin`, now |

| Realm role | Held by | Right |
|---|---|---|
| `agent-editor` | agent creators | Use the assistant and the factory: create, evaluate, publish and delete agents. |
| `resource-admin` | people of the IT | Prepare the company tools: declare and withdraw them, choose their teams, enter their access. |
| `platform-admin` | people who maintain the platform | Change the assistant, see and withdraw any agent. Holds the two roles above. |

Keycloak holds the ladder with composite roles: a token carries the roles its holder's role includes, and a service
checks one role only.

Outside the ladder:

- **A service** holds a role of its own, never a person's: `agent-publisher` changes the agent registry and calls the
  deployer and the evaluator.
- **Owning an object** is not a role: when a right must be limited to one's own agents, the agent keeps who created
  it.

The group `agent-creators` and the roles `governance` and `resource-owner` are removed. Groups hold teams only.

- **Agent registry**: an agent may carry the annotation `la-fabrique.github.io/roles`, comma-separated. The registry
  then lists the agent and its deployment only to a person holding one of these roles, in addition to the rule on
  groups. The assistant carries `roles: agent-editor` and no `groups` annotation. A `resource-admin` applies and
  deletes company tools, and nothing else.
- **Factory**: `/api` and `/mcp` refuse a person's token without the role `agent-editor` (403). The tool requests
  (`/api/tool-requests`) also answer a `resource-admin`: the IT follows them without creating agents. The factory
  UI reads the roles of the same token: it shows a `resource-admin` the tool requests alone, and a person with
  neither role one page saying the factory is reserved for the agent creators. Only a `platform-admin` changes the
  assistant; an `agent-editor` reads it.
- **Vault**: a `resource-admin` writes the access of the company tools, and nothing else.
- **Chat**: the link to the factory is offered to the holders of `agent-editor`.

```
Jean  (resource-admin) ──▶ prepares "Leave balances" for human-resources, enters its key
Paul  (agent-editor, group human-resources) ──▶ assistant ──▶ agent "conges" with "Leave balances"
Marie (group human-resources) ──chat──▶ uses "conges"; assistant hidden; factory-api ──▶ 403
Alice (platform-admin) ──▶ changes the assistant; withdraws an agent
Paul  ──▶ reads the assistant's workspace, cannot change it
```

## Consequences

- A later platform right is a level of the ladder on an entity, never a group nor a role named after a person.
- The words of the vision stay the people: an agent creator holds `agent-editor`, the IT holds `resource-admin`.
- The roles, those in use and those kept for later, are documented in `docs/development.md` ("Who sees what") and
  the word "resource" in the glossary; both follow every change of this list.
- Every group of the company may be used for tools and publication.
- The tokens for the audiences `agent-registry` and `factory-api` must carry the realm roles (`realm_access.roles`).
- The registry no longer needs `agent-publisher` to change a company tool; a person replaces the script's service
  account.
- The vault must map the Keycloak role `resource-admin` to the right to write the access of the company tools: not
  checked on OpenBao yet.
- The chat's link to the factory depends on Agent Chat: its app links are reserved by `groups` today. Until Agent
  Chat reserves a link by role, the link is shown to everyone, and the factory refuses those without the role.
- The last paragraph of ADR 20 (the assistant and the link are for the `agent-creators` group) no longer holds.
- The model shows the registry, the factory and the vault reading the person's roles from the Keycloak token, and
  a person who maintains the platform.
