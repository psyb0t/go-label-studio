# Changelog

All notable changes per release. Versions follow [semver](https://semver.org).

## v0.14.2, 2026-12-17

- Regenerated the generated code (8 files changed, 2205 insertions(+), 1488 deletions(-)).
- `ActingRoleStartRoleEnum`: removed.
- `ActingRoleStartRoleEnumAD`: removed.
- `ActingRoleStartRoleEnumAN`: removed.
- `ActingRoleStartRoleEnumMA`: removed.
- `ActingRoleStartRoleEnumRE`: removed.
- `ClientInterface.ApiOrganizationsServiceAccountsCreate`: added.
- `ClientInterface.ApiOrganizationsServiceAccountsCreateWithBody`: added.
- `ClientInterface.ApiOrganizationsServiceAccountsCreateWithFormdataBody`: added.
- `ClientInterface.ApiOrganizationsServiceAccountsTokenResetCreate`: added.
- `ClientWithResponsesInterface.ApiOrganizationsServiceAccountsCreateWithBodyWithResponse`: added.
- `ClientWithResponsesInterface.ApiOrganizationsServiceAccountsCreateWithFormdataBodyWithResponse`: added.
- `ClientWithResponsesInterface.ApiOrganizationsServiceAccountsCreateWithResponse`: added.
- `ClientWithResponsesInterface.ApiOrganizationsServiceAccountsTokenResetCreateWithResponse`: added.
- `(*Client).ApiOrganizationsServiceAccountsCreate`: added.
- `(*Client).ApiOrganizationsServiceAccountsCreateWithBody`: added.
- `(*Client).ApiOrganizationsServiceAccountsCreateWithFormdataBody`: added.
- `(*Client).ApiOrganizationsServiceAccountsTokenResetCreate`: added.
- `(*ClientWithResponses).ApiOrganizationsServiceAccountsCreateWithBodyWithResponse`: added.
- `(*ClientWithResponses).ApiOrganizationsServiceAccountsCreateWithFormdataBodyWithResponse`: added.
- `(*ClientWithResponses).ApiOrganizationsServiceAccountsCreateWithResponse`: added.
- `(*ClientWithResponses).ApiOrganizationsServiceAccountsTokenResetCreateWithResponse`: added.
- `ApiOrganizationsServiceAccountsCreateFormdataRequestBody`: added.
- `ApiOrganizationsServiceAccountsCreateJSONRequestBody`: added.
- `ApiOrganizationsServiceAccountsCreateMultipartRequestBody`: added.
- `ApiOrganizationsServiceAccountsCreateResponse`: added.
- `ApiOrganizationsServiceAccountsTokenResetCreateResponse`: added.
- `ClientInterface.ApiOrganizationsServiceAccountsCreate`: added.
- `ClientInterface.ApiOrganizationsServiceAccountsCreateWithBody`: added.
- `ClientInterface.ApiOrganizationsServiceAccountsCreateWithFormdataBody`: added.
- `ClientInterface.ApiOrganizationsServiceAccountsTokenResetCreate`: added.

## v0.14.1, 2026-12-16

- Added the endpoint `GET /api/projects/{id}/analytics/data-quality/agreement-analysis/over-time/`. `Client` has `ApiProjectsAnalyticsDataQualityAgreementAnalysisOverTimeRetrieve`, and `ClientWithResponses` has `ApiProjectsAnalyticsDataQualityAgreementAnalysisOverTimeRetrieveWithResponse`. The package also adds `ApiProjectsAnalyticsDataQualityAgreementAnalysisOverTimeRetrieveResponse`, `NewApiProjectsAnalyticsDataQualityAgreementAnalysisOverTimeRetrieveRequest` and `ParseApiProjectsAnalyticsDataQualityAgreementAnalysisOverTimeRetrieveResponse`.
- Added `ApiProjectsAnalyticsDataQualityAgreementAnalysisOverTimeRetrieveParams` and the enum `ApiProjectsAnalyticsDataQualityAgreementAnalysisOverTimeRetrieveParamsGranularity`. Its values are `Hourly`, `Daily`, `Weekly`, `Monthly` and `Yearly`, and it has a `Valid` method.
- Added the models `DataQualityAgreementOverTime`, `DataQualityAgreementOverTimeDimension` and `DataQualityAgreementOverTimeSeries`, and the enum `GranularityEnum` with the values `GranularityEnumHourly`, `GranularityEnumDaily`, `GranularityEnumWeekly`, `GranularityEnumMonthly` and `GranularityEnumYearly`.
- Added the matching methods to `ClientInterface` and `ClientWithResponsesInterface`. Code that calls the clients is unaffected, but a custom type that implements either interface must add them.
- Several generated types and methods moved between generated files. Their names and signatures are unchanged.

## v0.14.0, 2026-12-16

- Changed the type of `Annotation.LockedAnswers` from `interface{}` to `*[]map[string]interface{}`. Code that reads or sets the field must change.
- Removed the field `LockedAnswers` from `AnnotationRequest`, `AnnotationBulkSerializerWithSelectedItemsRequest` and `PatchedAnnotationRequest`. The field is now read only on `Annotation`.
- Several generated types and methods moved between generated files. Their names and signatures are unchanged.

## v0.13.2, 2026-12-15

- Added the field `LockedAnswers` (`interface{}`, JSON `locked_answers`) to `Annotation`, `AnnotationRequest`, `AnnotationBulkSerializerWithSelectedItemsRequest` and `PatchedAnnotationRequest`. For a partial annotation, it holds the answers that were pre-selected and locked, as result items. It is never part of the result.
- Several generated types and methods moved between generated files. Their names and signatures are unchanged.

## v0.13.1, 2026-12-12

- Added the endpoint `GET /api/tasks/{id}/people/`. `Client` has `ApiTasksPeopleRetrieve`, and `ClientWithResponses` has `ApiTasksPeopleRetrieveWithResponse`. The package also adds `ApiTasksPeopleRetrieveResponse`, `NewApiTasksPeopleRetrieveRequest` and `ParseApiTasksPeopleRetrieveResponse`.
- Added `ApiTasksPeopleRetrieveParams` with the required field `Kind`, an `ApiTasksPeopleRetrieveParamsKind`. The enum has the values `ApiTasksPeopleRetrieveParamsKindAnnotators`, `ApiTasksPeopleRetrieveParamsKindCommentAuthors` and `ApiTasksPeopleRetrieveParamsKindReviewers`, and a `Valid` method.
- Added the model `TaskPeople` with the field `People`, a `[]map[string]interface{}` that lists everyone behind one people column of a task.
- Added the matching methods to `ClientInterface` and `ClientWithResponsesInterface`. Code that calls the clients is unaffected, but a custom type that implements either interface must add them.
- Several generated types and methods moved between generated files. Their names and signatures are unchanged.

## v0.13.0, 2026-12-11

- Added the values `ApiTasksListParamsFieldsStatus` (`status`) and `ApiTasksListParamsFieldsResults` (`results`) to `ApiTasksListParamsFields`, and to its `Valid` method. They are lighter task list presets for polling large projects.
- Changed `TotalAnnotations` and `TotalPredictions` on `PaginatedRoleBasedTaskList` from `int` to `*int`. With `fields=status` or `fields=results`, the server returns them on the first page only. Callers must dereference them after a nil check.
- Updated the doc comments for `Title` on `AssociatedProject`, `Blueprint`, `BlueprintList`, `BlueprintRequest`, `PatchedBlueprintUpdateRequest` and `Project`. The limit is now 3 to 100 characters.
- Updated the doc comments for `ApiTasksListParams.Fields` and for `ApiTasksList` on `Client` and `ClientWithResponses`. They describe the new presets and how to poll large projects.
- Raised the Go version in `go.mod` to 1.26.12 and updated `Dockerfile.dev` to the Go 1.26.12 image. This picks up the fixes for three `net/http` vulnerabilities in the Go standard library, GO-2026-7049, GO-2026-7051 and GO-2026-7052.
- Several generated types and methods moved between generated files. Their names and signatures are unchanged.

## v0.12.4, 2026-12-10

- Updated the doc comment for `LowAgreementPartialAnnotations` on `AllRolesProjectList`, `LseProject`, `LseProjectResponse` and `PatchedLseProjectUpdateRequest`. It now says the option only applies when the interface code uses the `partialScope` prop.

## v0.12.3, 2026-12-04

- Added the field `LowAgreementPartialAnnotations`, a `*bool`, to `AllRolesProjectList`, `LseProject`, `LseProjectResponse` and `PatchedLseProjectUpdateRequest`. On Interfaces projects with a dimension source, it makes an extra annotator from Low Agreement Resolution answer only the dimensions still below the agreement threshold.
- Added the field `CustomInterfaceUsesPartialScope`, a `*bool`, to `AllRolesProjectList`, `LseProject` and `LseProjectResponse`. It reports whether the saved interface code reads the `partialScope` prop.
- Added the field `AskedDimensions`, a `*[]string`, to `Annotation`. It names the dimensions asked in a partial annotation and is null for a full annotation.
- Several generated types and methods moved between generated files. Their names and signatures are unchanged.

## v0.12.2, 2026-12-03

- Added the enum `LowAgreementSourceEnum` with the values `LowAgreementSourceEnumOverall`, `LowAgreementSourceEnumAnyDimension` and `LowAgreementSourceEnumSpecificDimensions`, and a `Valid` method.
- Added the field `LowAgreementSource`, a `*LowAgreementSourceEnum`, to `AllRolesProjectList`, `LseProject`, `LseProjectResponse` and `PatchedLseProjectUpdateRequest`. It sets which agreement Low Agreement Resolution compares with the agreement threshold.
- Added the field `LowAgreementDimensions`, a `*[]string`, to the same four types. It names the dimensions counted when the source is `specific_dimensions`.
- Updated the doc comments for `Region` and `Role` on `AWSCustomFunctionUpdateRequest` and for `Project` and `Region` on `GCPCustomFunctionUpdateRequest`. These fields are ignored, and the server-configured custom-metric values apply.
- Several generated types and methods moved between generated files. Their names and signatures are unchanged.

## v0.12.1, 2026-12-02

- Added the endpoint `GET /api/interfaces/deprecation-diagnostics/`. `Client` has `ApiInterfacesDeprecationDiagnosticsRetrieve`, and `ClientWithResponses` has `ApiInterfacesDeprecationDiagnosticsRetrieveWithResponse`. The package also adds `ApiInterfacesDeprecationDiagnosticsRetrieveResponse`, `NewApiInterfacesDeprecationDiagnosticsRetrieveRequest` and `ParseApiInterfacesDeprecationDiagnosticsRetrieveResponse`.
- Added the models `DeprecationDiagnosticsResponse`, `DeprecationDiagnosticSummary` and `DeprecationDiagnosticResource`.
- Added the field `RuntimeContractEra`, a `*int`, to `LseInterface` and `LseInterfaceList`.
- Added the field `CustomInterfaceRuntimeContractEra`, a `*int`, to `AllRolesProjectList`, `LseProject`, `LseProjectCreate` and `LseProjectResponse`. Both fields default to 1 when unstamped.
- Added the matching methods to `ClientInterface` and `ClientWithResponsesInterface`. Code that calls the clients is unaffected, but a custom type that implements either interface must add them.
- Several generated types and methods moved between generated files. Their names and signatures are unchanged.

## v0.12.0, 2026-12-01

- Added the endpoint `POST /api/blueprints/{share_id}/create-project`. `Client` has `ApiBlueprintsCreateProjectCreate`, and `ClientWithResponses` has `ApiBlueprintsCreateProjectCreateWithResponse`. The package also adds `ApiBlueprintsCreateProjectCreateResponse`, `NewApiBlueprintsCreateProjectCreateRequest` and `ParseApiBlueprintsCreateProjectCreateResponse`. Both client interfaces gain the new methods.
- Added the field `MaxExtraAnnotations`, a `*int`, to `AllRolesProjectList`, `LseProject`, `LseProjectResponse` and `PatchedLseProjectUpdateRequest`. It caps the extra annotations Low Agreement Resolution can add to a project. Null means no limit.
- Added the field `OrderByRole` to the `Explore` and `Labeling` structs inside `DmColumnDefaults`. It holds `AN`, a `*[]string` with the Annotators' own column order. This changes the anonymous struct type of `DmColumnDefaults` on `AllRolesProjectList`, `LseProject`, `LseProjectCreate`, `LseProjectCreateRequest`, `LseProjectResponse` and `PatchedLseProjectUpdateRequest`. Code that assigns a named or literal struct of the old shape to these fields must be updated.
- Updated the doc comments for `DmColumnDefaults` and `Order`. Several generated types and methods moved between generated files.

## v0.11.4, 2026-11-26

- Added the fields `Start` and `End`, both `*time.Time`, to `ApiProjectsStatsMemberPerformanceRowsRetrieveParams`. They filter the member performance rows by an inclusive ISO 8601 date range and are passed together.
- Added the same `Start` and `End` fields to `ApiProjectsStatsMemberPerformanceSummaryRetrieveParams`. `NewApiProjectsStatsMemberPerformanceRowsRetrieveRequest` and the summary request builder now send them as the `start` and `end` query parameters.
- Several generated request body aliases, such as `ApiStoragesDatabricksCreateJSONRequestBody`, moved between generated files. Their names and types are unchanged.

## v0.11.3, 2026-11-25

- Added the field `ActingRole` to `AnnotationHistory`. It is a `*string` that holds the role the user acted as when making the change.
- Added the model `SendInviteResponse` with the field `SkippedUserIds`.
- `ApiInviteSendEmailCreateResponse` now has a parsed `JSON200` field of type `*SendInviteResponse` and a `GetJSON200` method.
- Several generated types and methods moved between generated files. Their names and signatures are unchanged.

## v0.11.2, 2026-11-24

- Added the learning resource project assignment preview endpoint at `/api/learning-resources/{id}/project-assignment-preview/`. `Client` has `ApiLearningResourcesProjectAssignmentPreviewCreate`, with `WithBody` and `WithFormdataBody` variants, and `ClientWithResponses` has the matching `WithResponse` methods.
- Added the project courses-enabled endpoint at `/api/projects/{id}/learning-assignments/courses-enabled/`. `Client` has `ApiProjectsLearningAssignmentsCoursesEnabledPartialUpdate`, with `WithBody` and `WithFormdataBody` variants, and `ClientWithResponses` has the matching `WithResponse` methods.
- Each new endpoint also has a `New...Request` function, a `Parse...Response` function, a `...Response` type and JSON, formdata and multipart request body aliases, such as `ApiLearningResourcesProjectAssignmentPreviewCreateJSONRequestBody`.
- Added the models `AssignmentPreviewCounts`, `AssignmentPreviewProject`, `AssignmentPreviewRequestRequest`, `AssignmentPreviewResponse`, `ProjectCoursesEnabled` and `PatchedProjectCoursesEnabledRequest`.
- Added the fields `CoursesEnabled`, `HasAnnotationInstructions` and `HasReviewInstructions` to `AllRolesProjectList`, `LseProject` and `LseProjectResponse`.
- Added the matching methods to `ClientInterface` and `ClientWithResponsesInterface`. Code that calls the clients is unaffected, but a custom type that implements either interface must add them.
- Several generated types and methods moved between generated files. Their names and signatures are unchanged.

## v0.11.1, 2026-11-20

- Added the acting role endpoints under `/api/current-user/acting-role/`. `Client` and `ClientWithResponses` get `ApiCurrentUserActingRoleRetrieve`, `ApiCurrentUserActingRoleCreate` and `ApiCurrentUserActingRoleDestroy`. The create method has `WithBody` and `WithFormdataBody` variants, and `ClientWithResponses` has the matching `WithResponse` methods.
- Each new endpoint also has a `New...Request` function, a `Parse...Response` function and a `...Response` type, such as `ApiCurrentUserActingRoleCreateResponse`.
- Added the models `ActingRole` and `ActingRoleStartRequest`, and `ActingRoleStartRoleEnum` with the constants `ActingRoleStartRoleEnumAD`, `ActingRoleStartRoleEnumAN`, `ActingRoleStartRoleEnumMA` and `ActingRoleStartRoleEnumRE`. The enum has a `Valid` method.
- Added the request body aliases `ApiCurrentUserActingRoleCreateJSONRequestBody`, `ApiCurrentUserActingRoleCreateFormdataRequestBody` and `ApiCurrentUserActingRoleCreateMultipartRequestBody`.
- Added the matching methods to `ClientInterface` and `ClientWithResponsesInterface`. Code that calls the clients is unaffected, but a custom type that implements either interface must add them.
- Several generated types and methods moved between generated files. Their names and signatures are unchanged.

## v0.11.0, 2026-11-19

- Removed the learning resource certificate endpoints. `Client` loses `ApiLearningResourcesCertificatesList`, `ApiLearningResourcesCertificatesRevokeCreate` (with its `WithBody` and `WithFormdataBody` variants) and `ApiUsersMeCertificatesList`. `ClientWithResponses` loses the matching `WithResponse` methods, and `ClientInterface` and `ClientWithResponsesInterface` lose the same methods. Remove calls to them before upgrading.
- Removed the certificate types `Certificate`, `PaginatedCertificateList`, `RevokeCertificateRequest`, `ApiLearningResourcesCertificatesListParams`, the `ApiLearningResourcesCertificatesListResponse`, `ApiLearningResourcesCertificatesRevokeCreateResponse` and `ApiUsersMeCertificatesListResponse` types, the revoke request body aliases, and the matching `New...Request` and `Parse...Response` functions.
- Removed the `GenerateCertificateOnCompletion` field from `CourseImportResponse`, `LearningResource`, `LearningResourceDetail`, `LearningResourceList`, `LearningResourceRequest`, `LearningResourceUpdate`, `PatchedLearningResourceRequest` and `PatchedLearningResourceUpdateRequest`.
- Added the project interface compatibility endpoint. `Client` has `ApiProjectsInterfaceCompatibilityCreate`, `ApiProjectsInterfaceCompatibilityCreateWithBody` and `ApiProjectsInterfaceCompatibilityCreateWithFormdataBody`, and `ClientWithResponses` has the matching `WithResponse` methods. It also adds `ApiProjectsInterfaceCompatibilityCreateResponse`, the request body aliases, and the `New...Request` and `Parse...Response` functions.
- Added the models `InterfaceCompatibilityError`, `InterfaceCompatibilityRequestRequest` and `InterfaceCompatibilityResponse`.
- Added the `WorkspaceOrShared` query field to `ApiInterfacesListParams` and the `LatestPublishedVersion` field to `LseInterfaceList`.
- Several generated types and methods moved between generated files. Their names and signatures are unchanged.

## v0.10.2, 2026-11-18

- Added the project task data column endpoint. `Client` has `ApiProjectsTasksDataColumnCreate` and `ApiProjectsTasksDataColumnCreateWithBody`, and `ClientWithResponses` has `ApiProjectsTasksDataColumnCreateWithResponse` and `ApiProjectsTasksDataColumnCreateWithBodyWithResponse`. The endpoint also has `NewApiProjectsTasksDataColumnCreateRequest`, `NewApiProjectsTasksDataColumnCreateRequestWithBody`, `ParseApiProjectsTasksDataColumnCreateResponse`, `ApiProjectsTasksDataColumnCreateResponse` and `ApiProjectsTasksDataColumnCreateJSONRequestBody`.
- Added the models `TaskDataColumnRequest` and `TaskDataColumnResult`, and `TaskDataColumnValueTypeEnum` with the constants `TaskDataColumnValueTypeEnumNumber` and `TaskDataColumnValueTypeEnumString`. The enum has a `Valid` method.
- Added the `ImportId` field (`*int64`) to `LseTask`, `LseTaskRequest`, `LseTaskSerializerForReviewers`, `PatchedLseTaskRequest` and `TaskSimple`.
- Marked `ReviewSettings.RequeueRejectedTasksMode`, `ReviewSettings.RequeueRejectedTasksToAnnotator` and `ReviewSettingsRequest.RequeueRejectedTasksMode` as deprecated in their doc comments. Prefer `allowed_reject_actions`.
- Added the matching methods to `ClientInterface` and `ClientWithResponsesInterface`. Code that calls the clients is unaffected, but a custom type that implements either interface must add them.
- Several generated types and methods moved between generated files. Their names and signatures are unchanged.

## v0.10.1, 2026-11-17

- Added the learning resource history endpoints under `/api/learning-resources/{id}/history/`. `Client` and `ClientWithResponses` get `ApiLearningResourcesHistoryRetrieve`, `ApiLearningResourcesHistorySessionsSavesRetrieve`, `ApiLearningResourcesHistoryStatesRetrieve`, `ApiLearningResourcesHistoryStatesRestorePreviewRetrieve`, `ApiLearningResourcesHistoryStatesRestoreCreate` and `ApiLearningResourcesHistoryViewingCreate`.
- Added the history pin endpoints: `ApiLearningResourcesHistoryPinsCreate`, `ApiLearningResourcesHistoryPinsPartialUpdate` and `ApiLearningResourcesHistoryPinsDestroy`. The create, partial update and restore methods have `WithBody` and `WithFormdataBody` variants, and `ClientWithResponses` has the matching `WithResponse` methods. Each endpoint also has `New...Request` and `Parse...Response` functions and a `...Response` type.
- Added the models `HistoryListResponse`, `HistoryPin`, `HistorySession`, `HistorySessionPage`, `HistorySave`, `HistorySessionSavesResponse`, `HistoryStateResponse`, `HistoryStateModule`, `HistoryCurrent`, `HistoryDeletedPage`, `HistoryRestoredFrom`, `HistoryUser`, `HistoryViewingResponse`, `HistoryError` and `HistoryAnchorUnavailable`.
- Added `HistoryPinKindEnum` with the constants `HistoryPinKindEnumBeforeRestore`, `HistoryPinKindEnumNamed` and `HistoryPinKindEnumPublished`, and `CourseHistoryScopeEnum` with `CourseHistoryScopeEnumCourse` and `CourseHistoryScopeEnumPage`. Both have a `Valid` method.
- Added `ApiLearningResourcesHistoryRetrieveParams`, `ApiLearningResourcesHistoryStatesRestorePreviewRetrieveParams` and the enum `ApiLearningResourcesHistoryStatesRestorePreviewRetrieveParamsScope`, plus the request body aliases for the new endpoints.
- Added the matching methods to `ClientInterface` and `ClientWithResponsesInterface`. Code that calls the clients is unaffected, but a custom type that implements either interface must add them.
- Several generated types and methods moved between generated files. Their names and signatures are unchanged.

## v0.10.0, 2026-11-13

- Breaking: removed 16 fields from `DefaultRole`: `AnnotatorReviewerFirewallEnabledAt`, `CustomInterfacesEnabled`, `CustomScriptsEnabledAt`, `EmailNotificationSettings`, `EmbedDomains`, `EmbedEnabled`, `EmbedSettings`, `ExternalId`, `ExtraDataOnActivityLogs`, `InterfaceSettings`, `LabelStreamNavigationDisabledAt`, `Organization`, `ReactCodeSettings`, `ReadOnlyQuickViewEnabledAt` and `Slug`. `DefaultRole` now only has `DefaultRole`. This also removes the `Slug` field added in v0.9.0.
- Breaking: removed the same fields from `PatchedDefaultRoleRequest`, which now only has `DefaultRole`. Migration: stop setting or reading the removed fields.
- Breaking: `DefaultRole.DefaultRole` changed from `*OrganizationRoleEnum` to `DefaultRoleDefaultRoleEnum` (not a pointer). `PatchedDefaultRoleRequest.DefaultRole` changed from `*OrganizationRoleEnum` to `*DefaultRoleDefaultRoleEnum`. The owner (`OW`) and deactivated (`DI`) roles are no longer valid values. Migration: use the new enum type.
- Added `DefaultRoleDefaultRoleEnum` with the constants `DefaultRoleDefaultRoleEnumAD`, `DefaultRoleDefaultRoleEnumAN`, `DefaultRoleDefaultRoleEnumMA`, `DefaultRoleDefaultRoleEnumNO` and `DefaultRoleDefaultRoleEnumRE`, and a `Valid` method.
- Several generated functions and request body types moved between generated files. Their names and signatures are unchanged.

## v0.9.0, 2026-11-12

- Breaking: removed `Organization` (`*int`) from `LseProjectCreateRequest` and `PatchedLseProjectUpdateRequest`. Migration: stop setting `Organization` in project create and update requests.
- Added `ChatCompletionRequestRequest.Project` (`int`, JSON `project`). It is the ID of a project the caller can access whose labeling config contains a Chat tag. The field is required, so chat completion requests must set it.
- Added `DefaultRole.Slug` (`*string`, optional), the DNS-safe organization slug used to build the default primary domain.
- Updated the doc comments on `ApiProjectsExportFormatsRetrieve` in the client interfaces to match the new spec text.
- Moved `ApiStoragesS3sValidateCreateJSONRequestBody` to another generated file. Its name and type are unchanged.
- Raised the Go version in `go.mod`, `Dockerfile.dev` and the setup reference from 1.26.10 to 1.26.11. This picks up the fix for GO-2026-6859, a `net/http` vulnerability reported by `govulncheck`.

## v0.8.1, 2026-11-10

- Added `Ephemeral` (`*bool`), `Since` (`*time.Time`) and `Until` (`*time.Time`) to `Export`, `LseExportCreate` and `LseExportCreateRequest`. `Since` and `Until` limit an export snapshot to tasks whose `updated_at` falls in the window `[since, until)`. `Ephemeral` hides the export from list endpoints.
- The doc comments on `ApiProjectsExportsCreateWithBody` and its variants describe incremental exports and ephemeral exports.
- Added `MemberSkill.ClaimedLevel`, `MemberSkill.FailedLevel` and `MemberSkill.VerifiedLevel` (`*string`), and `MemberSkill.Levels` (`*[]map[string]string`). All are optional.
- Added `OrganizationMemberSkillsOption.Levels` (`*[]map[string]string`, optional).
- The doc comments on `Blueprint.ShareId` and `BlueprintList.ShareId` now say it is the public identifier used in share links. They no longer say "base64 encoded id".
- Several generated methods and request body types moved between generated files. Their names and signatures are unchanged.

## v0.8.0, 2026-11-07

- Breaking: the upload endpoint, `POST /api/learning-resources/{id}/upload/`, now takes only multipart form data. Removed the JSON and form-urlencoded variants: `Client.ApiLearningResourcesUploadCreate`, `Client.ApiLearningResourcesUploadCreateWithFormdataBody`, `ClientWithResponses.ApiLearningResourcesUploadCreateWithResponse`, `ClientWithResponses.ApiLearningResourcesUploadCreateWithFormdataBodyWithResponse`, `NewApiLearningResourcesUploadCreateRequest` and `NewApiLearningResourcesUploadCreateRequestWithFormdataBody`. Also removed `ApiLearningResourcesUploadCreateJSONRequestBody` and `ApiLearningResourcesUploadCreateFormdataRequestBody`, and the matching methods of `ClientInterface` and `ClientWithResponsesInterface`. Migration: call the `WithBody` methods with a multipart body.
- Breaking: `ApiLearningResourcesUploadCreateMultipartRequestBody` changed from an alias of `LearningResourceRequest` to a new type based on `ApiLearningResourcesUploadCreateMultipartBody`.
- Added `ApiLearningResourcesUploadCreateMultipartBody` with the optional fields `AllowExternal` (`*bool`), `DryRun` (`*bool`), `File` (`*openapi_types.File`) and `Url` (`*string`). The upload endpoint now also imports, and its doc comments say "Upload or import a file for a learning resource".
- Added `LearningResourceUploadResponse.Status` (`LearningResourceUploadResponseStatusEnum`).
- Added `LearningResourceUploadResponseStatusEnum` with the constants `LearningResourceUploadResponseStatusEnumExternal`, `LearningResourceUploadResponseStatusEnumImportable`, `LearningResourceUploadResponseStatusEnumImported`, `LearningResourceUploadResponseStatusEnumUnchanged` and `LearningResourceUploadResponseStatusEnumUploaded`, and a `Valid` method.
- Added `PatchedLseUserSerializerUpdateRequest.CurrentPassword` (`*string`, optional). The server requires it when users change their own password.
- Several generated types and methods moved between generated files. Their names and signatures are unchanged.

## v0.7.1, 2026-11-06

- Added the course export endpoint, `GET /api/learning-resources/{id}/export/`: `Client.ApiLearningResourcesExportRetrieve`, `ClientWithResponses.ApiLearningResourcesExportRetrieveWithResponse`, `NewApiLearningResourcesExportRetrieveRequest`, `ParseApiLearningResourcesExportRetrieveResponse` and `ApiLearningResourcesExportRetrieveResponse`.
- Added `ApiLearningResourcesExportRetrieveParams` with the optional `IncludeAudioVideo`, `IncludeImages` and `IncludeOther` (`*bool`). Each one bundles the referenced files, and the server then returns a zip.
- Added the course import endpoint, `POST /api/learning-resources/import/`: `Client.ApiLearningResourcesImportCreateWithBody`, `ClientWithResponses.ApiLearningResourcesImportCreateWithBodyWithResponse`, `NewApiLearningResourcesImportCreateRequestWithBody`, `ParseApiLearningResourcesImportCreateResponse` and `ApiLearningResourcesImportCreateResponse`.
- Added the multipart body types `ApiLearningResourcesImportCreateMultipartBody` (fields `File`, `Title`, `Workspace`) and `ApiLearningResourcesImportCreateMultipartRequestBody`.
- Added the models `CourseExportPayload` and `CourseImportResponse`.
- Added the matching methods to `ClientInterface` and `ClientWithResponsesInterface`. Code that calls the clients is unaffected, but a custom type that implements either interface must add them.
- Several generated types and methods moved between generated files. Their names and signatures are unchanged.

## v0.7.0, 2026-11-05

- Breaking: `BulkResetCourseProgressRequest.UserIds` changed from `[]int` to `*[]int` and is now optional in JSON (`omitempty`). Migration: pass `&ids` instead of `ids`.
- Added `SelectAll` (`*bool`), `Filters` (`*BulkResetCourseProgressFiltersRequest`) and `ExpectedCount` (`*int`) to `BulkResetCourseProgressRequest`. With `SelectAll`, the bulk course progress reset covers every learner matching `Filters`. The server answers 409 when `ExpectedCount` no longer matches.
- Added `BulkResetCourseProgressFiltersRequest` with the optional fields `CourseCompletedAfter`, `CourseCompletedBefore`, `CourseCompletedNever`, `CourseStartedAfter`, `CourseStartedBefore`, `Search` and `Status`, all `*string`.
- The doc comments on `ApiLearningResourcesUserProgressBulkResetCreate` and its variants describe the new `select_all` mode.
- Several `Api...RequestBody` aliases and the `Get`, `Set` and `UnmarshalJSON` methods of `ApiProjectsStatsDataFilterRetrieve200JSONResponseBody_UserFilters_Stats_Item` moved between generated files. Their names and types are unchanged.

## v0.6.0, 2026-11-03

- Breaking: removed `ExternalId` from `LseS3ExportStorageRequest`, `LseS3ImportStorageRequest`, `PatchedLseS3ExportStorageRequest` and `PatchedLseS3ImportStorageRequest`. The upstream spec now marks the AWS external ID as set by the server. `LseS3ExportStorage.ExternalId` and `LseS3ImportStorage.ExternalId` stay as response fields. Migration: stop setting `ExternalId` in these requests.
- Breaking: removed `PatchedLseUserSerializerUpdateRequest.Username`. Migration: stop setting `Username` in user update requests.
- Added `StateSourceEnum` with the constants `StateSourceEnumAuto` and `StateSourceEnumManual`, and a `Valid` method.
- Added `StateSource` (`*StateSourceEnum`), `StateMarkedDoneAt` (`*time.Time`) and `StateMarkedDoneBy` (`*UserSimple`) to `AllRolesProjectList`, `LseProject` and `LseProjectResponse`. They show whether a manager marked the project as Done or the state comes from tasks.
- The `MarshalJSON` method of `ApiProjectsStatsDataFilterRetrieve200JSONResponseBody_UserFilters_Stats_Item` moved to another generated file. Its behavior is unchanged.

## v0.5.0, 2026-11-02

- Breaking: removed the whole datasets API. The upstream spec no longer has the `/api/datasets/` endpoints. The `ApiDatasets...` methods are gone from `Client`, `ClientWithResponses`, `ClientInterface` and `ClientWithResponsesInterface`, along with their `New...Request` and `Parse...Response` functions, `...Response` types, `...Params` types and `...RequestBody` aliases. This covers datasets, dataset members, views, import, columns and task metadata.
- Breaking: removed the dataset storage endpoints: `ApiDatasetStoragesList`, `ApiDatasetStoragesTypesRetrieve` and the Azure, GCS and S3 variants, such as `ApiDatasetStoragesS3Create`, `ApiDatasetStoragesGcsSyncCreate` and `ApiDatasetStoragesAzureValidateCreate`, with their response, params and request body types.
- Breaking: removed the models `Dataset`, `DatasetRequest`, `PatchedDatasetRequest`, `DatasetColumn`, `DatasetColumnsResponse`, `DatasetColumnVisibilityDefaults`, `DatasetImportCandidatesCreateRequest`, `DatasetImportCandidatesResponse`, `PatchedDatasetImportCandidatesPatchRequest`, `DatasetMember`, `DatasetMemberRequest`, `DatasetView`, `DatasetViewRequest`, `PatchedDatasetViewRequest`, `DatasetTasksMetadataResponse`, `DatasetStorageAvailableDataType`, `DatasetStorageColumnType` and `DatasetStorageColumnsResponse`.
- Breaking: removed the storage models `AzureDatasetStorage`, `GCSDatasetStorage`, `S3DatasetStorage`, their `...Request` types and the `PatchedAzureDatasetStorageRequest`, `PatchedGCSDatasetStorageRequest` and `PatchedS3DatasetStorageRequest` types. Removed the filter types `ChildFilterRequest`, `FilterGroupRequest` and `FilterRequest`. Migration: stop calling these endpoints and using these types.
- Breaking: `ApiLearningResourcesRetrieve` and `ApiLearningResourcesTakeRetrieve` now take a params argument, `*ApiLearningResourcesRetrieveParams` and `*ApiLearningResourcesTakeRetrieveParams`, after the id. The same applies to the `WithResponse` methods, the interface methods and `NewApiLearningResourcesRetrieveRequest` and `NewApiLearningResourcesTakeRetrieveRequest`. Migration: pass `nil` to keep the old behavior.
- Added `ApiLearningResourcesRetrieveParams.Omit` and `ApiLearningResourcesTakeRetrieveParams.Omit` (`*string`, query `omit`, optional). It lists response fields to leave out, such as `content` or `modules`.
- Generated code moved between files. Names and types of the remaining API are unchanged.

## v0.4.2, 2026-10-30

- Documentation only. The doc comments on `LseTask.Annotations`, `LseTaskSerializerForAnnotators.Annotations`, `LseTaskSerializerForReviewers.Annotations` and `ApiAnnotationHistoryRetrieve` (client, `ClientWithResponses` and both interfaces) no longer mention a feature flag or FIT-720 lazy loading.
- `ApiOrganizationsMemberTagsPartialUpdateJSONRequestBody` moved to another generated file. Its name and type (`PatchedOrganizationMemberTagRequest`) are unchanged.

## v0.4.1, 2026-10-29

- Added the quiz attempts endpoint, `GET /api/learning-resources/{id}/user-progress/{user_id}/quiz-attempts/`: `Client.ApiLearningResourcesUserProgressQuizAttemptsRetrieve`, `ClientWithResponses.ApiLearningResourcesUserProgressQuizAttemptsRetrieveWithResponse`, `NewApiLearningResourcesUserProgressQuizAttemptsRetrieveRequest`, `ParseApiLearningResourcesUserProgressQuizAttemptsRetrieveResponse` and `ApiLearningResourcesUserProgressQuizAttemptsRetrieveResponse`.
- Added the matching methods to `ClientInterface` and `ClientWithResponsesInterface`. Code that calls the clients is unaffected, but a custom type that implements either interface must add them.
- Added the response models `QuizAttempt`, `QuizAttemptHistory`, `QuizAttemptHistoryQuiz`, `QuizAttemptQuestion` and `QuizLegacyResult`.
- Added `ApiWorkspacesListParams.InterfaceTargets` (`*bool`, query `interface_targets`, optional). It limits the list to workspaces you can save an interface into.
- Several generated methods and response types moved between generated files. Their names and signatures are unchanged.

## v0.4.0, 2026-10-28

- Breaking: `ProjectMemberBulkAssignRolesRequest.Role` changed from `AssignableOrganizationRoleEnum` to the new `ProjectMemberBulkAssignRolesRoleEnum`. The upstream spec now allows only reviewer and annotator roles for this request. Migration: use the new constants instead of `AssignableOrganizationRoleEnum` values.
- Added `ProjectMemberBulkAssignRolesRoleEnum` with the constants `ProjectMemberBulkAssignRolesRoleEnumRE` (reviewer) and `ProjectMemberBulkAssignRolesRoleEnumAN` (annotator), and a `Valid` method.
- Several `Api...RequestBody` type aliases, such as `ApiPredictionsCreateJSONRequestBody`, moved between generated files. Their names and types are unchanged.

## v0.3.2, 2026-10-28

- Updated Semgrep in the development image to 1.182.1 and refreshed its locked dependencies. certifi 2026.10.23 drops the emSign root CAs whose intermediate keys were compromised (GHSA-6q48-6c7w-9gw2).
- Dependabot no longer opens pull requests for `mcp` or the OpenTelemetry packages in `requirements-semgrep.txt`. Semgrep pins their versions itself, so bumping one of them on its own cannot install.
- Updated kin-openapi, which the code generator uses, from 0.142.0 to 0.149.0. The newer version fixes several panics on malformed specs reported in GitHub security advisories.
- The security scan merges its two gitleaks runs into one SARIF run. GitHub code scanning rejects a report with two runs from the same tool, so no scan results had been uploaded.

## v0.3.1, 2026-10-27

- The development image is based on Debian (`golang:1.26.10-trixie`) instead of Alpine. Alpine keeps only the latest build of each package, so the exact pins broke the image build whenever a package was updated. System packages now come from the snapshot.debian.org date the base image was built from, which keeps them fixed for a given base image digest. jq 1.8.2, shellcheck 0.11.0 and shfmt 3.13.1 keep their versions, and Semgrep runs in its own virtual environment.

## v0.3.0, 2026-10-23

- Breaking: `ApiOrganizationsMembershipsSearchCreate` and `ApiWorkspacesMembershipsBulkCreate` now take a `*ApiOrganizationsMembershipsSearchCreateParams` or `*ApiWorkspacesMembershipsBulkCreateParams` argument after the id. This applies to the `WithBody` and `WithFormdataBody` variants, the `ClientWithResponses` `...WithResponse` variants, the matching `ClientInterface` and `ClientWithResponsesInterface` methods, and the `NewApiOrganizationsMembershipsSearchCreateRequest*` and `NewApiWorkspacesMembershipsBulkCreateRequest*` builders. Migration: pass `nil` for the new argument to keep the old behavior.
- Added `ApiOrganizationsMembershipsSearchCreateParams` (field `IncludeSkills`) and `ApiWorkspacesMembershipsBulkCreateParams` (fields `Filters`, `Role`, `Search`, `Tags`, `UserLastActivityGte`, `UserLastActivityLte` and others the spec lists).
- Added `MemberSkill`, `MemberSkillStatusEnum` and its constants `MemberSkillStatusEnumFailed`, `MemberSkillStatusEnumSelfReported` and `MemberSkillStatusEnumVerified`.
- Added `LseOrganizationMemberList.Skills` and `PaginatedProjectMember.Skills` (`*[]MemberSkill`, optional).
- Added `IncludeSkills` to `ApiOrganizationsMembershipsSearchListParams` and `ApiProjectsMembersPaginatedListParams`.
- Added `Filters`, `UserLastActivityGte` and `UserLastActivityLte` to `ApiProjectsMembersBulkCreateParams`, and `Ids` to `ApiProjectsMembersBulkDestroyParams`.
- Added `ConfigurablePermissionOption.ExcludedBy` (`*string`, optional), the broader permission that supersedes this one.

## v0.2.1, 2026-10-22

- Added `AllRolesProjectList.IsOnboardingProject` (`*bool`, JSON `is_onboarding_project`, optional). The upstream spec describes it as an onboarding project that contributors must pass before identity verification.
- `ApiProjectsPartialUpdateMultipartRequestBody` moved to another generated file. Its name and type (`PatchedLseProjectUpdateRequest`) are unchanged.
- The module now requires Go 1.26.10 or newer. The previous Go 1.26.9 has a `crypto/x509` vulnerability (GO-2026-6809) that 1.26.10 fixes.
- The development image uses Go 1.26.10 and a newer `ca-certificates` package, because the old package version is gone from the Alpine index.

## v0.2.0, 2026-10-20

- `Label.CreatedBy` and `Label.Organization` changed from `int` to `*int` and are now optional in JSON (`omitempty`).
- Removed `CreatedBy` and `Organization` from `PatchedLabelRequest`, `ProjectTemplateRequest` and `PatchedProjectTemplateRequest`. The upstream spec no longer accepts them in requests.
- The `ApiProjectsPartialUpdate*RequestBody` type aliases moved between generated files. Their names and types are unchanged.

## v0.1.2, 2026-10-17

- Documentation only. The agent skill explains how to look up every endpoint, parameter and model with `go doc` or on pkg.go.dev, and declares its license.
- The skill no longer lists the API credentials under OpenClaw's `requires.env`, which kept OpenClaw from loading it until they were set. It requires only `go`; the credentials are still documented as what your program reads.
- The README points to the full API reference, and the examples in the README and the skill were checked against the current code.

## v0.1.1, 2026-10-17

- `make sec` no longer fails on the generated client's free-form JSON fields. Semgrep's unsafe-deserialization-interface rule is skipped for the generated client only. It still runs on handwritten code, and every other rule still runs on the generated client.

## v0.1.0, 2026-10-17

- Added `labelstudio`, a REST client generated with oapi-codegen from HumanSignal's Label Studio API document (OpenAPI 3.0.3; the document's `info.version` is empty). It covers all 376 paths, including projects, tasks, annotations, predictions, imports, exports, storage, users, organizations, workspaces, webhooks and ML backends.
- Number fields are `float64` instead of oapi-codegen's default `float32`.
- `make generate` downloads the current spec from `https://raw.githubusercontent.com/HumanSignal/label-studio-client-generator/master/fern/openapi/openapi.yaml` and regenerates the client. The spec is not committed.
