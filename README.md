# Rilo · Core V2

Expo / React Native budgeting app. The original navy, blue, and green visual system is retained. Navigation now uses Expo Router; all calculations live in `src/core/budget.ts`.

## Run

Use Node 24, then `npm ci` and `npm start` (or `npm run web`). Choose a paycheck date and amount in Paychecks, add extra income in Income, and add dated bills in Bills. The Home screen selects an upcoming paycheck by default; choose any date to review its plan.

## iPhone testing from Codespaces

After `npm ci`, run `npx expo login` and sign in with the same Expo account used in Expo Go on the iPhone. Run `npm run phone`. Accept the Expo tunnel helper install if prompted. Open Expo Go and select the running project under Projects, or scan the terminal QR code with the iPhone Camera. Keep Codespaces running and the tunnel URL private; Ctrl+C closes it. Expo Go must support SDK 58. If it does not, use `npm run web` for browser testing. Browser and native budgets are separate: export from Backup first and restore on the phone if needed.

## Link Expo for standalone builds

Run `npm run expo:link` once in an interactive terminal. Sign in to Expo and select or create Rilo under your account. Check the owner and project ID in app.json before committing that change on a feature branch. Never commit credentials. Linking does not submit a build.

Use `npx eas-cli@latest build --platform ios --profile production` for a store build after Apple Developer enrollment. TestFlight submission is separate. The simulator profile targets a Mac simulator only; preview uses internal distribution and requires registered devices on iOS. Verify notification permissions and delivery on a real device before release.

## Budget rules

- All money is stored as integer cents. Forms accept positive dollar amounts with up to two decimals.
- Each paycheck has its own amount, date, and expected/received status. “Add next biweekly paycheck” opens an editable entry 14 days later; it does not mark future money received.
- Extra income belongs to an explicitly selected paycheck and can be added, edited, deleted, moved, or marked received/expected.
- Available now = received paycheck + received extra income − all assigned bills. Expected income appears only in the forecast. A negative amount means the plan is not funded yet.
- Bills automatically use the latest paycheck on or before their due date unless explicitly assigned to another check. Bills before the first check remain unassigned and are flagged on Home. Adding or changing paycheck dates recalculates automatic assignments.
- Paid bills remain reserved, so marking a bill paid cannot inflate available money. This is a paycheck allocation planner, not a bank balance or transaction ledger. No carryover is assumed between plans.
- Bills and paychecks remain individual editable occurrences. Use **Set repeats** on an existing entry to opt into a weekly, biweekly, or monthly schedule. Automatic generation never creates bank transactions.
- A paycheck cannot be deleted until its assigned income and bills have been moved or deleted. All deletes require confirmation.
- The side-gig goal is one reusable target applied to each selected paycheck. It never counts as income.

## Repeating bills and paycheck scheduling

1. Add a real bill or paycheck (or use one you already entered).
2. Choose **Set repeats**, select weekly / every 2 weeks / monthly, review the next dates, and confirm.
3. On Bills and Paychecks, each repeating bill or income source appears once with its next three occurrence dates and per-payment amounts/status. **Manage occurrences** expands its saved payments for editing, paid/unpaid status, and deletion. Unscheduled bills and paychecks stay separate. Received/expected status is managed per paycheck; linked bills and extra income still prevent accidental paycheck deletion. The preview can show dates beyond the 90-day planning window, labeled as not yet in your plan; it does not create or reserve money for those preview-only dates.
4. Rilo generates occurrences through 90 days from today on load, on budget changes, and while the app stays open. It does not run a background service while closed; reopening catches up.

Monthly schedules keep the original day as their anchor: January 31 becomes February 28/29, then March 31. New bills are always unpaid and use automatic paycheck assignment; new paychecks are always expected. The original entry keeps its ID, status, amount, and bill assignment.

A persisted schedule cursor and stable occurrence IDs prevent duplicate generation on reload and prevent deleted entries from reappearing. Matching existing manual entries (same name, date, and amount) are skipped without overwriting them. Different named paycheck streams can share a date.

**Repeating bills/paychecks** controls let you pause/resume and edit future name, amount, category, and end date. Edits apply only to occurrences not already generated. Existing entries, including paid/received history and occurrences beyond a newly shortened end date, remain available for individual editing/deletion. Resume catches up missed occurrences. To change cadence or anchor date, pause the old schedule and create a new schedule from a new entry; review overlapping entries first.

Schedules start from entries no more than one year old (or future entries) to avoid accidentally generating years of history. Existing Core V2 data stays under the same storage key and loads without requiring a reset; nothing repeats until you opt in.

## Saved data

Budget data is stored locally on the device/browser using AsyncStorage, under `rilo.budget.v2`. It is not cloud synced or encrypted. There is no bank connection. The prior branch contained only hardcoded demo amounts and no persisted income to migrate; V2 starts empty rather than treating demo money as real balances.

Saved data is schema-validated before loading. Failed loads block editing and preserve the original data; Retry attempts loading again. Failed saves show a visible retry action. Writes are serialized so a slower old write cannot overwrite newer edits. Do not clear app/browser storage if you need to retain your budget.

## Backup and restore

The **Backup** tab exports a timestamped `.json` file with paychecks, extra income, bills, schedules/cursors, statuses, assignments, and goals. Web requests a browser download. Native devices open the system save/share sheet; choose Save to Files or another location to retain it. Files are unencrypted and should be kept private. A download/share-sheet action is not proof that the user finished saving the file.

Choose a backup file to validate and preview its export time and record counts. Only a supported Rilo backup up to 5 MiB is accepted. **Cancel** leaves current data unchanged. **Confirm replace and restore** replaces the budget, not merges it; active schedules catch up through the next 90 days. Existing paid/received status and schedule cursors are preserved.

Before replacement, Rilo saves a local recovery copy under `rilo.restore.previous.v1`. **Undo last restore** replaces all changes since that restore with this copy and survives a normal app/browser restart. Successful undo removes the copy. If cleanup fails, the app reports that the budget was restored but the recovery copy remains. Only the latest recovery snapshot is retained. A recovery-copy write failure prevents replacement; a main write failure leaves the existing budget intact. Restore/undo operations are serialized behind pending autosaves and block editing while writing.

Recovery copies are local; clearing device/browser storage removes them too. Keep exported files outside browser storage to recover after a reset or move to another device. File pickers, native sharing, and browser download behavior still require device-level review.

## Bill reminders

Open **View bill reminders** from Home or Bills. The in-app list is available on every platform and shows unpaid bills across all paychecks: overdue, due today, and the next 7 or 30 days. Marking a bill paid updates the budget and removes it from this list.

On native iOS/Android, opt into device notifications, choose due-day-only or 1/3/7 days before plus due day, and set a local 24-hour time. Permission is requested only after pressing Enable/Save; notifications default off. A 10-second test reminder is available after enabling. OS permission denial is reported and can be rechecked with Refresh after changing device settings. Native apps need a development/release build including the new notifications plugin; SDK 58 Expo Go supports local notifications, but physical-device checks are required before release.

Safari/web gets the in-app list only. It does not receive background push/device alerts, and no SMS is sent. This change does not add a server or messaging subscription.

Only actual unpaid bill occurrences produce device events. Reminders are calculated in local device time across DST, with past events skipped rather than delivered in a burst. Device settings/OS scheduling can delay or suppress delivery. Reopen Rilo after timezone changes. Scheduled local notifications can fire while the app is closed, but the planning horizon only refreshes while opening/using the app.

A scoped reconciliation queue updates only Rilo bill-reminder events when bills are edited, paid, deleted, restored, or regenerated. Unchanged requests are retained; duplicates and obsolete requests are cancelled. At most the earliest 60 pending alerts are targeted, less any unrelated requests already occupying the app's queue; remaining events are reported and refreshed as space opens. No bank/payment transaction is triggered.

Per-device preferences are stored under `rilo.reminders.v1` and are deliberately separate from exported budget backups and OS permissions. Restoring a budget retains current device preferences and reconciles notifications to the restored bills. Failed sync/cancellation is visible; older alerts may remain until successfully refreshed. Notification taps open the reminders screen.

## Review and validation

`npm test` runs money, income-status, paid-bill, assignment, date, deletion, saved-schema, and recurrence regression tests. `npm run typecheck` and `npm run lint` check the application. `npx expo export --platform web` verifies bundling. GitHub Actions runs these checks on this feature branch and pull requests. iOS/Android hardware testing is still needed before release.

Reminder work is prepared on `feature/bill-reminders`; main is not modified or merged automatically. SMS reminders, bank sync, and dedicated debt tracking are future work.

## GitHub automation

Open an issue as evega380-cyber with a title beginning with [Rilo] and describe the desired behavior and acceptance criteria. A separate ChatGPT task checks hourly and prepares a feature PR for review. GitHub Actions checks feature branches, PRs and main.

### Enable automatic TestFlight delivery once

1. Run npm run expo:link and merge the resulting app.json project link after checking the Expo owner, slug and project ID.
2. Confirm com.evega380.rilo in Apple Developer and create the matching App Store Connect record. Run the interactive production build above to set up signing. Run npx eas-cli@latest submit -p ios --latest to configure Apple submission credentials and verify the first upload. Set up an internal TestFlight group with automatic distribution and add your tester account.
3. In GitHub Settings → Secrets and variables → Actions, store an Expo access token as the secret EXPO_TOKEN. Set the repository variable ASC_APP_ID to the numeric Apple ID under App Information. Set RILO_TESTFLIGHT to true last.
4. Run Rilo checks manually on main or merge a change. Successful checks on main start a signed build and automatic upload. Check EAS submissions and TestFlight for processing status. Builds can consume Expo credits. Set RILO_TESTFLIGHT to false to pause future builds. Public release requires separate manual action in App Store Connect.
