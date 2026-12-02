# Migration plan

The `@ansible/react-json-chart-builder` implementation is being moved into
`ansible/ansible-ui` at `frontend/awx/analytics/chartBuilder` so AWX analytics
no longer relies on a separately published package.

## Known consumers

Repository-level searches found these application consumers:

- `ansible/ansible-ui` on `devel`, which will move its AWX analytics imports
  and remove the npm dependency.
- `ansible-automation-platform/aap-ui` on `stable-2.7`, which still uses the
  package. It needs a matching backport after the upstream migration lands.

No broader public consumer inventory has been verified. Consumers outside
those repositories should continue using the published package until they have
their own migration target.

## Deprecation sequence

1. Merge the in-repository implementation into `ansible/ansible-ui` and verify
   its tests and chart behavior.
2. Backport the same change to `aap-ui` `stable-2.7` and migrate any other
   confirmed consumers.
3. Publish a deprecation notice for the npm package that points consumers to
   their migration guidance.
4. Archive this repository after package deprecation and consumer migration.

The README notice describes this planned migration. The registry package has
not been deprecated yet.
