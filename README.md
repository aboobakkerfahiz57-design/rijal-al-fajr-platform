# Rijal Al-Fajr Attendance package

## Files
- `attendance_migration.sql`: additive QR-token, attendance RPC and photo-access migration.
- `attendance.html`: supervisor login, QR-only camera scanner, manual membership lookup, registered photo display, Mark Present.
- `supabase/functions/supervisor-admin/index.ts`: server-side supervisor account creation, password reset, block/unblock.
- `dashboard-integration.js`: examples for Founder / Masjid dashboard buttons.

## Important pre-deployment checks
1. Back up the Supabase project.
2. Confirm `extensions.gen_random_bytes` and `extensions.digest` are available. Your existing token function already uses `extensions.digest`; the migration uses `extensions.gen_random_bytes`.
3. The migration assumes a supervisor has one active Masjid assignment. If multiple assignments are required, add a Masjid selector and pass the selected Masjid to the RPC.
4. The Edge Function assumes the `profiles` row can be upserted after Auth user creation and that the listed profile columns exist (confirmed: user_id, full_name, email, phone, role, is_active, created_at, updated_at).
5. Masjid President creation is limited to `volunteer`. Founder can create `volunteer` or `imam`. President creation should remain governed by the existing Masjid approval workflow.
6. The QR payload is `RAFATTEND:<64-hex-token>`. It is distinct from the participant profile QR and NFC UID. The existing membership card/profile QR will not automatically become an Attendance QR; use the QR management RPC to generate one.
7. The migration does not modify `raf_nfc_checkin`, `get_raf_participant_profile`, NFC tables, existing attendance triggers or existing attendance records.

## Apply
- Review the SQL file before running it in Supabase SQL Editor.
- Deploy the Edge Function with secrets:
  - `SUPABASE_URL`
  - `SUPABASE_ANON_KEY`
  - `SUPABASE_SERVICE_ROLE_KEY` (server-side secret only)
- Publish `attendance.html` over HTTPS on GitHub Pages.
- Test with a dedicated test Masjid, test supervisor, test participant, and an open Fajr session during the 04:00–06:00 IST window.

## Generate / revoke QR
Authenticated Founder or assigned Masjid President calls:
```js
const { data, error } = await supabase.rpc("raf_manage_attendance_qr", {
  p_membership_id: membershipId,
  p_action: "generate"
});
// data.qr_payload is the one-time raw payload for rendering as a QR image.
// Store/download the generated QR image securely; do not log the token.
```
Revoke:
```js
await supabase.rpc("raf_manage_attendance_qr", {
  p_membership_id: membershipId,
  p_action: "revoke"
});
```

## Dashboard integration
See `dashboard-integration.js`. It shows the calls; it is not a replacement for your existing Founder/Masjid dashboard source files.

## Critical operational note
This package is a first integration build and has not been executed against your live Supabase project. Apply first in a test project or after backup. Review any SQL errors before retrying. Never put the service-role key in HTML, GitHub, or browser JavaScript.
