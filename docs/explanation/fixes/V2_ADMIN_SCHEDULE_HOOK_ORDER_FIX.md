# V2 Admin Schedule Hook Order Fix

## Issue and root cause

Fixed in version: **1.0.73**

Associated issue: [jftl6y/simplechat#2](https://github.com/jftl6y/simplechat/issues/2).

Opening `/v2/admin` could show "This view failed to render" with React error
#300: "Rendered fewer hooks than expected." The Backup & Recovery schedule
called `useDmValue('include_source_blobs')` only while source-file backups were
unlocked.

Before settings loaded, the hook ran. When the response marked
`include_source_blobs_manageable` as false, the short-circuit expression skipped
the hook on the next render. This occurs when Enhanced Citations is disabled.
The error boundary kept the sidebar available but replaced the admin view with
the error message.

## Technical changes and impact

- [DataManagementSchedule.tsx](../../../application/v2_ui/src/components/admin/dataManagement/DataManagementSchedule.tsx)
  now reads the source-file backup value unconditionally, then applies the lock
  when computing the included-surface count.
- [config.py](../../../application/single_app/config.py) increments the application
  version from `1.0.72` to `1.0.73`.
- [Browser regression coverage](../../../ui_tests/test_v2_admin_backup_recovery.py)
  loads settings with source-file backups both locked and unlocked.

Locked source-file controls remain disabled and excluded from the scope count.
Unlocked controls remain editable. Reading the value does not modify the stored
setting, save settings, or enable Enhanced Citations. No API, authentication,
backup policy, or deployment workflow changes are required.

## Validation

The locked-state browser case reproduced React #300 against the unfixed
production bundle. After the fix:

- Six focused browser cases passed: both scope-lock states, all cards in light
  and dark themes, saving backup settings, and discarding backup edits.
- Nine related functional and parity checks passed.
- The production TypeScript/Vite build passed, with its large-chunk warning.
- The browser-asset guard reported zero findings for the changed application
  files with the built V2 output required.

Commands run from the repository root:

```powershell
npm --prefix .\application\v2_ui run build
.\.venv\Scripts\python.exe -m pytest .\ui_tests\test_v2_admin_backup_recovery.py -q -k 'schedule_renders_when_source_blob_access_loads or backup_settings_join_the_save_bar or discard_drops_backup_edits or every_backup_recovery_card_renders' --tb=short
.\.venv\Scripts\python.exe -m pytest .\functional_tests\test_v2_admin_backup_recovery.py .\functional_tests\test_v2_admin_backup_recovery_parity.py -q --tb=short
.\.venv\Scripts\python.exe .\scripts\check_browser_assets.py --require-v2-build .\application\v2_ui\src\components\admin\dataManagement\DataManagementSchedule.tsx .\application\single_app\config.py
```

Browser tests use the real built SPA with intercepted, in-memory API responses
and check that the new cases produce no writes or browser errors. They do not
validate live Azure services. Rebuild and redeploy the container to apply the
fix to an existing deployment.
