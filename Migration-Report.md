# Bitbucket to GitHub Migration Report

**Migration Date:** 2025-11-07 17:43:37
**Source:** Bitbucket `kloostermannerflab/falcon-swr-client`
**Destination:** GitHub `falcon-eyrie/falcon-swr-client`

## Executive Summary

- **Total Issues Migrated:** 13
  - Real Issues: 13
  - Placeholders: 0
- **Total Pull Requests Processed:** 11
  - Migrated: 11
  - As GitHub PRs: 1
  - As GitHub Issues: 10
- **Total Attachments:** 0

## Table of Contents

1. [Issues Migration](#issues-migration)
   - [Issue Types](#issue-types)
2. [Pull Requests Migration](#pull-requests-migration)
3. [Milestones](#milestones)
4. [User Mapping](#user-mapping)
5. [Attachment Handling](#attachment-handling)
6. [Link Rewriting](#link-rewriting)
7. [Migration Statistics](#migration-statistics)

---

## Issues Migration

**Total Issues:** 13

| BB # | GH # | Title | Reporter | State | Kind | Comments | Attachments | Links | Remarks |
|------|------|-------|----------|-------|------|----------|-------------|-------|---------|
| [#1](https://bitbucket.org/kloostermannerflab/falcon-swr-client/issues/1/make-the-graph-window-as-the-two-other) | [#1](https://github.com/falcon-eyrie/falcon-swr-client/issues/1) | Make the graph window as the two other pans with t... | marine chaput | new | enhancement | 1 | 0 | 0 | - |
| [#2](https://bitbucket.org/kloostermannerflab/falcon-swr-client/issues/2/encoding-decoding-of-the-graph-incorrect) | [#2](https://github.com/falcon-eyrie/falcon-swr-client/issues/2) | Encoding/Decoding of the graph incorrect when mult... | marine chaput | resolved | bug | 1 | 0 | 0 | - |
| [#3](https://bitbucket.org/kloostermannerflab/falcon-swr-client/issues/3/enlight-useful-processors) | [#3](https://github.com/falcon-eyrie/falcon-swr-client/issues/3) | Enlight useful processors | marine chaput | new | enhancement | 0 | 0 | 0 | - |
| [#4](https://bitbucket.org/kloostermannerflab/falcon-swr-client/issues/4/clickable-event-open-small-subset-window) | [#4](https://github.com/falcon-eyrie/falcon-swr-client/issues/4) | Clickable event - open small subset window with th... | marine chaput | new | enhancement | 1 | 0 | 0 | - |
| [#5](https://bitbucket.org/kloostermannerflab/falcon-swr-client/issues/5/reorganize-clients-to-have-different-sub) | [#5](https://github.com/falcon-eyrie/falcon-swr-client/issues/5) | Reorganize clients to have different sub-clients r... | marine chaput | new | enhancement | 0 | 0 | 0 | - |
| [#6](https://bitbucket.org/kloostermannerflab/falcon-swr-client/issues/6/editing-structured-values-in-the-graph) | [#6](https://github.com/falcon-eyrie/falcon-swr-client/issues/6) | Editing structured values in the graph view trigge... | James Collier | new | bug | 0 | 0 | 0 | - |
| [#7](https://bitbucket.org/kloostermannerflab/falcon-swr-client/issues/7/when-updating-a-checkbox-option-it-is) | [#7](https://github.com/falcon-eyrie/falcon-swr-client/issues/7) | When updating a checkbox option it is updated in f... | James Collier | resolved | bug | 3 | 0 | 2 | - |
| [#8](https://bitbucket.org/kloostermannerflab/falcon-swr-client/issues/8/create-a-pop-up-window-when-using) | [#8](https://github.com/falcon-eyrie/falcon-swr-client/issues/8) | Create a pop-up window when using ZmqSerializer wi... | marine chaput | new | enhancement | 0 | 0 | 0 | - |
| [#9](https://bitbucket.org/kloostermannerflab/falcon-swr-client/issues/9/if-the-number-of-edges-and-nodes-in-the) | [#9](https://github.com/falcon-eyrie/falcon-swr-client/issues/9) | If the number of edges and nodes in the decoded gr... | James Collier | new | bug | 0 | 0 | 0 | - |
| [#10](https://bitbucket.org/kloostermannerflab/falcon-swr-client/issues/10/gui-config-in-cache) | [#10](https://github.com/falcon-eyrie/falcon-swr-client/issues/10) | GUI config in cache | marine chaput | new | enhancement | 0 | 0 | 0 | - |
| [#11](https://bitbucket.org/kloostermannerflab/falcon-swr-client/issues/11/new-client-decoding-client) | [#11](https://github.com/falcon-eyrie/falcon-swr-client/issues/11) | New client : Decoding client | marine chaput | new | enhancement | 0 | 0 | 0 | - |
| [#12](https://bitbucket.org/kloostermannerflab/falcon-swr-client/issues/12/new-client-ripple-disruption-behavior) | [#12](https://github.com/falcon-eyrie/falcon-swr-client/issues/12) | New client : Ripple disruption behavior based | marine chaput | new | enhancement | 0 | 0 | 0 | - |
| [#13](https://bitbucket.org/kloostermannerflab/falcon-swr-client/issues/13/changing-a-numeric-state-value-has-no) | [#13](https://github.com/falcon-eyrie/falcon-swr-client/issues/13) | Changing a numeric state value has no effect | James Collier | resolved | bug | 3 | 0 | 3 | - |

### Issue Types

**Unique Issue Types Found:** 2

**Issue Types:**

- **bug**: 5 issues
- **enhancement**: 8 issues

**Issue Type Mapping Summary:**

- **Using native GitHub issue types:** 13 issues
- **Using labels (fallback):** 0 issues
- **No type specified:** 0 issues

**Successfully mapped to native GitHub types:**

- **enhancement** (8 issues) → GitHub type **Feature**
- **bug** (5 issues) → GitHub type **Bug**

**Note:** Use these types in your `issue_type_mapping` configuration to map to GitHub issue types.

---

## Pull Requests Migration

**Total Pull Requests:** 11

| BB PR # | GH # | Type | Title | Author | State | Source → Dest | Comments | Links | Remarks |
|---------|------|------|-------|--------|-------|---------------|----------|-------|---------|
| [PR #1](https://bitbucket.org/kloostermannerflab/falcon-swr-client/pull-requests/1) | [Issue #14](https://github.com/falcon-eyrie/falcon-swr-client/issues/14) | Issue | Rough bridge implementation | James Collier | MERGED | `rough_bridge_im` → `master` | 4 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #2](https://bitbucket.org/kloostermannerflab/falcon-swr-client/pull-requests/2) | [Issue #15](https://github.com/falcon-eyrie/falcon-swr-client/issues/15) | Issue | Reorganise bridge code | James Collier | MERGED | `reorg_bridge` → `master` | 2 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #3](https://bitbucket.org/kloostermannerflab/falcon-swr-client/pull-requests/3) | [Issue #16](https://github.com/falcon-eyrie/falcon-swr-client/issues/16) | Issue | Integrate new client with new bridge | James Collier | MERGED | `integrate` → `master` | 3 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #4](https://bitbucket.org/kloostermannerflab/falcon-swr-client/pull-requests/4) | [Issue #17](https://github.com/falcon-eyrie/falcon-swr-client/issues/17) | Issue | Implement flatbuffer packets reading | marine chaput | MERGED | `implement_flatb` → `master` | 66 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge |
| [PR #5](https://bitbucket.org/kloostermannerflab/falcon-swr-client/pull-requests/5) | [Issue #18](https://github.com/falcon-eyrie/falcon-swr-client/issues/18) | Issue | Fix some client lint errors | James Collier | MERGED | `fix_lint_errors` → `master` | 3 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #6](https://bitbucket.org/kloostermannerflab/falcon-swr-client/pull-requests/6) | [Issue #19](https://github.com/falcon-eyrie/falcon-swr-client/issues/19) | Issue | Bugfix/2 model multiple connections betw... | James Collier | MERGED | `bugfix/2_model_` → `master` | 12 | 1 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #7](https://bitbucket.org/kloostermannerflab/falcon-swr-client/pull-requests/7) | [Issue #20](https://github.com/falcon-eyrie/falcon-swr-client/issues/20) | Issue | Add tests for graph diff | James Collier | MERGED | `test/add_tests_` → `master` | 4 | 2 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #8](https://bitbucket.org/kloostermannerflab/falcon-swr-client/pull-requests/8) | [Issue #21](https://github.com/falcon-eyrie/falcon-swr-client/issues/21) | Issue | Fix code formatting in client tests | James Collier | MERGED | `client-code-for` → `master` | 3 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #9](https://bitbucket.org/kloostermannerflab/falcon-swr-client/pull-requests/9) | [Issue #22](https://github.com/falcon-eyrie/falcon-swr-client/issues/22) | Issue | Fixes an issue ignoring numeric state ch... | James Collier | MERGED | `fix_state_chang` → `master` | 2 | 1 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #10](https://bitbucket.org/kloostermannerflab/falcon-swr-client/pull-requests/10) | [Issue #23](https://github.com/falcon-eyrie/falcon-swr-client/issues/23) | Issue | update documentation for test the falcon... | marine chaput | MERGED | `update_document` → `master` | 6 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #11](https://bitbucket.org/kloostermannerflab/falcon-swr-client/pull-requests/11) | [PR #24](https://github.com/falcon-eyrie/falcon-swr-client/pull/24) | PR | Use babel infrastructure to build JS for... | James Collier | OPEN | `support_older_b` → `master` | 5 | 0 | Migrated as GitHub PR<br>Branches exist on GitHub |

---

## Milestones

**Total Milestones Processed:** 2
  - Created on GitHub: 2
  - Already Existed (Duplicates): 0

| Name | GitHub # | State | Due Date | Description | Remarks |
|------|----------|-------|----------|-------------|---------|
| 2.0.0 | #1 | open | None | None | Created successfully |
| 3.0.0 | #2 | open | None | None | Created successfully |

---

## User Mapping

**Total Users Processed:** 10
  - Successfully Mapped: 5
  - Failed Mappings: 5

| Bitbucket User | GitHub User | Success | Timestamp | Reason |
|----------------|-------------|---------|-----------|--------|
| Davide Ciliberti | dcili | ✅ | 2025-11-07 17:43:37 | Mapped successfully |
| Fabian Kloosterman | fkloosterman | ✅ | 2025-11-07 17:43:37 | Mapped successfully |
| fkloosterman | fkloosterman | ✅ | 2025-11-07 17:43:37 | Mapped successfully |
| Fabian | fkloosterman | ✅ | 2025-11-07 17:43:37 | Mapped successfully |
| Hugo Bohy | N/A | ❌ | 2025-11-07 17:43:37 | No GitHub user found or invalid mapping |
| James Collier | N/A | ❌ | 2025-11-07 17:43:37 | No GitHub user found or invalid mapping |
| Luca La Fisca | N/A | ❌ | 2025-11-07 17:43:37 | No GitHub user found or invalid mapping |
| Unknown (deleted user) | N/A | ❌ | 2025-11-07 17:43:37 | No GitHub user found or invalid mapping |
| marine chaput | MarineChap | ✅ | 2025-11-07 17:43:37 | Mapped successfully |
| thpar | N/A | ❌ | 2025-11-07 17:43:37 | No GitHub user found or invalid mapping |

### Recommendations for Failed Mappings

For users that failed to map:
- Verify that the GitHub user exists and is spelled correctly in the mapping configuration.
- Check if the user has a GitHub account and update the mapping accordingly.
- For account IDs, ensure they are resolved to usernames via API lookup.
- Consider manual intervention: Create GitHub accounts or update mappings in the configuration file.

---

## Attachment Handling

**Total Attachments Processed:** 2
  - Successfully Uploaded: 0
  - Require Manual Upload: 2

| File Path | Size | Type | Uploaded | Target URL | Found In | Error/Instructions |
|-----------|------|------|----------|------------|----------|---------------------|
| /home/fakl/migration/migration_final/migrate/kloostermannerflab_falcon-swr-client/attachments_temp/2992498657-image.png | Unknown | Unknown | ❌ | - | Issue #1 | - |
| /home/fakl/migration/migration_final/migrate/kloostermannerflab_falcon-swr-client/attachments_temp/3663641266-client.gif | Unknown | Unknown | ❌ | - | PR #4 | - |

### Manual Upload Instructions

For attachments requiring manual upload:
1. Locate the file in the attachments directory (e.g., `attachments_temp/`).
2. Navigate to the corresponding GitHub issue.
3. Drag and drop the file into the comment box to upload and embed it.
4. If size limits are encountered, consider compressing the file or splitting large attachments.

### Errors Encountered

- **/home/fakl/migration/migration_final/migrate/kloostermannerflab_falcon-swr-client/attachments_temp/2992498657-image.png**: -
  - Suggested Resolution: Drag and drop to GitHub issue
- **/home/fakl/migration/migration_final/migrate/kloostermannerflab_falcon-swr-client/attachments_temp/3663641266-client.gif**: -
  - Suggested Resolution: Drag and drop to GitHub issue

---

## Link Rewriting

**Total Links and Mentions Processed:** 13
  - Successfully Rewritten: 11
  - Failed Rewrites: 2

| Original | Rewritten | Type | Reason | Found In |
|----------|-----------|------|--------|----------|
| #7 | #7 | short_issue_ref | mapped | Issue #7 Comment #1 |
| #7 | #7 | short_issue_ref | mapped | Issue #7 Comment #3 |
| #13 | #13 | short_issue_ref | mapped | Issue #13 Comment #1 |
| #13 | #13 | short_issue_ref | mapped | Issue #13 Comment #2 |
| #13 | #13 | short_issue_ref | mapped | Issue #13 Comment #3 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #4 Comment #35 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #4 Comment #36 |
| @{5eb175a796bbcb0b8571ad64} | **James Collier** *(Bitbucket user, no GitHub account)* | mention | unmapped | PR #4 Comment #37 |
| #2 | #2 | short_issue_ref | mapped | PR #6 |
| @{5eb175a796bbcb0b8571ad64} | **James Collier** *(Bitbucket user, no GitHub account)* | mention | unmapped | PR #6 Comment #1 |
| #7 | #7 | short_issue_ref | mapped | PR #7 |
| #7 | #7 | short_issue_ref | mapped | PR #7 Comment #1 |
| #13 | #13 | short_issue_ref | mapped | PR #9 |

### Manual Update Instructions

For links that failed to rewrite:
- **Internal Links**: Search for the original Bitbucket issue/PR number in the GitHub repository and replace with the new GitHub link.
- **External Links**: Verify if the external resource still exists and update the URL if necessary.
- **User Mentions**: Ensure the user mapping is correct; update mentions to the corresponding GitHub usernames.
- Use search and replace tools in GitHub or scripts to bulk update failed rewrites.

---

## Migration Statistics

### Issues

- Total issues processed: 13
- Real issues: 13
- Placeholder issues: 0
- Open issues: 10
- Closed issues: 3
- Total comments: 9
- Total attachments: 0

### Pull Requests

- Total PRs processed: 11
- Migrated as GitHub PRs: 1
- Migrated as GitHub Issues: 10
  - Due to merged/closed state: 10
  - Due to missing branches: 0
- Total PR comments: 110

### Pull Request States

- MERGED: 10
- OPEN: 1

---

## Notes

- All issues maintain their original numbering from Bitbucket (with placeholders for gaps)
- Pull requests share the same numbering sequence as issues on GitHub
- Merged/closed PRs were migrated as issues to avoid re-merging code
- Original metadata (dates, authors, URLs) are preserved in issue/PR descriptions
- All comments include original author and timestamp information
**Migration completed:** 2025-11-07 17:43:37

---

*This report was automatically generated by the Bitbucket to GitHub migration script.*