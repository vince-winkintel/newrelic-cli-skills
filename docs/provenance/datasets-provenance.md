# Dataset reference provenance (historical)

Moved from `aimonitoring/references/datasets.md` at 1.0.17. This file is not part of the published skill.

## Immutable provenance

Implementation and tests are pinned to New Relic CLI commit
`05ba094109ac9db08c72c6e13f213ee8c58f0959` (v0.117.0):

- [Dataset search and output](https://github.com/newrelic/newrelic-cli/blob/05ba094109ac9db08c72c6e13f213ee8c58f0959/internal/aimonitoring/command_dataset_search.go), [tests](https://github.com/newrelic/newrelic-cli/blob/05ba094109ac9db08c72c6e13f213ee8c58f0959/internal/aimonitoring/command_dataset_search_test.go).
- [Version listing and output conversion](https://github.com/newrelic/newrelic-cli/blob/05ba094109ac9db08c72c6e13f213ee8c58f0959/internal/aimonitoring/command_dataset_version_list.go), [tests](https://github.com/newrelic/newrelic-cli/blob/05ba094109ac9db08c72c6e13f213ee8c58f0959/internal/aimonitoring/command_dataset_version_list_test.go).
- [Dataset deletion](https://github.com/newrelic/newrelic-cli/blob/05ba094109ac9db08c72c6e13f213ee8c58f0959/internal/aimonitoring/command_dataset_delete.go), [tests](https://github.com/newrelic/newrelic-cli/blob/05ba094109ac9db08c72c6e13f213ee8c58f0959/internal/aimonitoring/command_dataset_delete_test.go).
- [Version deletion](https://github.com/newrelic/newrelic-cli/blob/05ba094109ac9db08c72c6e13f213ee8c58f0959/internal/aimonitoring/command_dataset_delete_version.go), [tests](https://github.com/newrelic/newrelic-cli/blob/05ba094109ac9db08c72c6e13f213ee8c58f0959/internal/aimonitoring/command_dataset_delete_version_test.go).
- [Pagination](https://github.com/newrelic/newrelic-cli/blob/05ba094109ac9db08c72c6e13f213ee8c58f0959/internal/aimonitoring/entity_search.go), [confirmation](https://github.com/newrelic/newrelic-cli/blob/05ba094109ac9db08c72c6e13f213ee8c58f0959/internal/aimonitoring/helpers.go), [profile precedence](https://github.com/newrelic/newrelic-cli/blob/05ba094109ac9db08c72c6e13f213ee8c58f0959/internal/config/api/api.go), and [client dependency](https://github.com/newrelic/newrelic-cli/blob/05ba094109ac9db08c72c6e13f213ee8c58f0959/go.mod).

- Identity preflight: client-go v2.99.0 [user](https://github.com/newrelic/newrelic-client-go/blob/46412357823288e56f818154d6f88f9087fd6aed/pkg/users/users_api.go) and [organization](https://github.com/newrelic/newrelic-client-go/blob/46412357823288e56f818154d6f88f9087fd6aed/pkg/organization/organization_api.go) queries; CLI [region selection](https://github.com/newrelic/newrelic-cli/blob/05ba094109ac9db08c72c6e13f213ee8c58f0959/internal/client/client.go).
- Exact-read limitations: client-go [AIM search](https://github.com/newrelic/newrelic-client-go/blob/46412357823288e56f818154d6f88f9087fd6aed/pkg/aimonitoring/aimonitoring_api.go), [AIM types](https://github.com/newrelic/newrelic-client-go/blob/46412357823288e56f818154d6f88f9087fd6aed/pkg/aimonitoring/types.go), [FleetControl lookup](https://github.com/newrelic/newrelic-client-go/blob/46412357823288e56f818154d6f88f9087fd6aed/pkg/fleetcontrol/fleetcontrol_api.go), [FleetControl decoder](https://github.com/newrelic/newrelic-client-go/blob/46412357823288e56f818154d6f88f9087fd6aed/pkg/fleetcontrol/types.go), and [GraphQL error handling](https://github.com/newrelic/newrelic-client-go/blob/46412357823288e56f818154d6f88f9087fd6aed/internal/http/graphql.go). These sources are not a live-schema or authorization test.
- Confirmation input: [survey v2.3.7](https://github.com/AlecAivazis/survey/blob/fa37277e6394c29db7bcc94062cb30cd7785a126/confirm.go).

### Source refresh through v0.117.8

The [complete v0.117.6...v0.117.8 comparison](https://github.com/newrelic/newrelic-cli/compare/607819c84ccc0d75f2a28680811a3aed778d126f...523952f7e10a378e8d98f114683455ba6cfd301f)
adds records and CSV creation in v0.117.7 (`4c01306799a601b3a6f288b265b8a68909d66813`),
then JSON creation in v0.117.8 (`523952f7e10a378e8d98f114683455ba6cfd301f`).
The v0.117.7 release notes have no feature bullets; source establishes its additions.

- [Record reads](https://github.com/newrelic/newrelic-cli/blob/523952f7e10a378e8d98f114683455ba6cfd301f/internal/aimonitoring/command_dataset_records.go) and [mocked tests](https://github.com/newrelic/newrelic-cli/blob/523952f7e10a378e8d98f114683455ba6cfd301f/internal/aimonitoring/command_dataset_records_test.go).
- [CSV parsing/upload](https://github.com/newrelic/newrelic-cli/blob/523952f7e10a378e8d98f114683455ba6cfd301f/internal/aimonitoring/command_dataset_create_csv.go) and [mocked tests](https://github.com/newrelic/newrelic-cli/blob/523952f7e10a378e8d98f114683455ba6cfd301f/internal/aimonitoring/command_dataset_create_csv_test.go).
- [JSON parsing/encoding/upload](https://github.com/newrelic/newrelic-cli/blob/523952f7e10a378e8d98f114683455ba6cfd301f/internal/aimonitoring/command_dataset_create_json.go) and [mocked tests](https://github.com/newrelic/newrelic-cli/blob/523952f7e10a378e8d98f114683455ba6cfd301f/internal/aimonitoring/command_dataset_create_json_test.go).
- [Upstream examples and response fields](https://github.com/newrelic/newrelic-cli/blob/523952f7e10a378e8d98f114683455ba6cfd301f/internal/aimonitoring/README.md).
- Account resolution: [active profile API](https://github.com/newrelic/newrelic-cli/blob/523952f7e10a378e8d98f114683455ba6cfd301f/internal/config/api/api.go) and [environment-before-flag store](https://github.com/newrelic/newrelic-cli/blob/523952f7e10a378e8d98f114683455ba6cfd301f/internal/config/json_store.go).
- Record output/input types: [client-go v2.99.0](https://github.com/newrelic/newrelic-client-go/blob/46412357823288e56f818154d6f88f9087fd6aed/pkg/aimonitoring/types.go). CSV flag parsing: [pflag v1.0.5](https://github.com/spf13/pflag/blob/2e9d26c8c37aae03e3f9d4e90b7116f5accb7cab/string_slice.go). JSON key matching/duplicates: [Go decoder](https://github.com/golang/go/blob/go1.26.11/src/encoding/json/decode.go).

These are source-backed summaries. Upstream tests were read, not executed; they
exercise mocked requests, not live service acceptance. No binary help was captured.
Retained help captures and their original provenance are historical, not evidence
of v0.117.8 help or runtime behavior.
