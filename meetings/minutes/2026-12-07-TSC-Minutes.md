# Minutes from the 2026-12-07 Laminas Technical Steering Committee Meeting

- When: 2026-12-07 at 19:00 UTC, until 19:55 UTC
- Where: Laminas Slack #tsc-meeting channel
- Attending:
    - Frank Brückner
    - Julian Somesan
    - Matthew Weier O'Phinney
    - Michał Bundyra

Quorum WAS NOT met (4 out of 16 members were present).

## Agenda

### Move laminas-cache-storage-deprecated-factory to Security-Only Maintenance Mode

[laminas-cache-storage-deprecated-factory](https://github.com/laminas/laminas-cache-storage-deprecated-factory) was intended to be used as a migration to [laminas-cache](https://github.com/laminas/laminas-cache) v3 in a more backwards-compatible way.
Since nobody has asked for support to be added for PHP 8.5 or 8.6, it could be moved into security-only maintenance mode.

#### Discussion

Frank proposed that the factory be kept, but its repo should be moved into security-only maintenance mode.

#### Decisions

Matthew created an async vote, which passed.

### Move laminas-psr7bridge to Security-Only Maintenance Mode

Remove [laminas-psr7bridge](https://github.com/laminas/laminas-psr7bridge) from [mezzio-laminasrouter](https://github.com/mezzio/mezzio-laminasrouter) via [this PR](https://github.com/mezzio/mezzio-laminasrouter/pull/54), then move laminas-psr7bridge into security-only maintenance mode.

#### Discussion

Matthew was in favor of the change.

#### Decisions

Matthew created an async vote, which passed.

### Nomination of Tyrsson

Frank spoke before the meeting with [Joey Smith (@tyrsson)](https://github.com/tyrsson) who was in favor of joining the Laminas TSC.

#### Discussion

Frank opined that making Tyrsson a TSC member would benefit the committee.
Tyrsson reminded the group that he has worked on the Laminas project and can allocate additional time to it.

#### Decisions

Matthew created an async vote, which passed.
