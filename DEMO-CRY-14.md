# CRY-14: M1 Session Persistence and Resumption

**Linear:** https://linear.app/crystalos/issue/CRY-14/m1-session-persistence-and-resumption  
**State:** Backlog  
**Milestone:** M1 — Make a team successful in adoption of CrystalOS

## Summary

Persist session data so users can resume existing agent sessions, including cache continuity and its contribution to reported token savings.

## Scope

- Persist the session data needed for agent-driven resumption (e.g., the agent's session selector).
- Account for cache continuity and its contribution to token-savings reporting where measurable.

## Completion Outcome

A user can return to an existing managed session with the required context intact.

## Open Questions

- Define what must survive sandbox shutdown/recreation.
- Determine how cache-related savings will be measured; do not treat warm-cache savings as proven without a measurement basis.
