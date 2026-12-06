---
title: カレンダー連携・予定リマインダー プライバシーポリシー / Privacy Policy
---

# カレンダー連携・予定リマインダー プライバシーポリシー

制定日: 2026-12-06  
事業者: Subspace Craftworks（個人）  
対象アプリ: スマートフォン版「カレンダー連携」、Wear OS ウォッチ版「予定リマインダー」（パッケージ名 `jp.subspacecraftworks.wearcalendar`）  
連絡先: hello@subspace-craftworks.jp

## 1. 基本方針

本アプリは、開発者のサーバーを持たず、インターネットにも接続しません（Android の INTERNET 権限を宣言していません）。利用者の情報を開発者が収集することはありません。

## 2. 取り扱う情報と権限

| 情報・権限 | 目的 | 保存・送信 |
|---|---|---|
| カレンダーの予定（タイトル、開始・終了時刻、カレンダー ID。終日予定は除く）。権限: READ_CALENDAR | 今日の予定を一覧し、開始前に通知するため。 | 端末内（アプリ専用の設定領域）に保存します。ウォッチ側の求めに応じて、スマートフォンが今日の予定をウォッチへ送ります（Google Play 開発者サービスの端末間通信。ご自身の端末間のみ）。開発者は受け取りません。予定の変更・削除は行いません。 |
| 通知設定（有効/無効、何分前か） | 通知のタイミングを決めるため。 | 端末内にのみ保存します。 |
| 通知（POST_NOTIFICATIONS）、バイブレーション（VIBRATE） | 予定の開始前にお知らせするため。通知には予定のタイトルが表示されます。 | 端末内で完結します。 |
| 正確なアラーム（SCHEDULE_EXACT_ALARM）、起動時の受信（RECEIVE_BOOT_COMPLETED） | 指定した時刻に通知を出し、再起動後に通知の予約を戻すため。 | 端末内で完結します。 |
| 同期設定の読み取り（READ_SYNC_SETTINGS）、カレンダー同期の要求 | カレンダーアプリ側の同期を依頼し、最新の予定を読み込むため。 | 同期の通信は、お使いのカレンダーアカウントの同期機能（Google カレンダーなど）が行います。本アプリ自身は通信しません。自動同期の設定は変更しません。 |

## 3. 取り扱わない情報

アカウント登録、広告、利用状況の解析、クラッシュ報告、第三者への提供・販売は行いません。これらの SDK も組み込んでいません。端末のログには、カレンダーのアカウント種別など診断用の最小限の情報のみが出る場合があり、予定のタイトルやアカウント名は含めません。

## 4. 第三者サービス

端末間通信に Google Play 開発者サービス（Google LLC）を使います。その取り扱いは Google のプライバシーポリシーに従います。カレンダーアカウントの同期は、お使いのカレンダーサービスの規約・ポリシーに従います。

## 5. 削除

開発者はデータを保持していないため、削除の依頼先はありません。端末内のデータは、アプリのデータ消去またはアプリの削除で消えます。カレンダー等の許可は端末の設定からいつでも取り消せます。

## 6. 子どものプライバシー

本アプリは情報を収集しないため、年齢にかかわらず同じ扱いです。

## 7. 変更

内容を変更するときは、このページを更新し、制定日の下に改定日と変更内容を記載します。重要な変更（情報の収集や送信を始める場合など）は、アプリの更新とあわせて告知します。

## 8. お問い合わせ

Subspace Craftworks hello@subspace-craftworks.jp

---

# Privacy Policy (English)

Effective date: 2026-12-06  
Developer: Subspace Craftworks (individual)  
Apps: "Calendar Link" (phone) and "Event Reminder" (Wear OS) (package `jp.subspacecraftworks.wearcalendar`)  
Contact: hello@subspace-craftworks.jp

## 1. Summary

The app has no developer server and does not connect to the internet (it does not declare the Android INTERNET permission). The developer does not collect your data.

## 2. Information and permissions

| Information / permission | Purpose | Storage / transfer |
|---|---|---|
| Calendar events (title, start/end time, calendar ID; all-day events excluded). READ_CALENDAR | List today's events and notify before they start. | Stored on the device (app-private storage). When the watch asks, the phone sends today's events to the watch through Google Play services, between your own devices only. The developer does not receive them. The app never edits or deletes events. |
| Reminder settings (on/off, minutes before) | To time notifications. | Stored on the device only. |
| Notifications (POST_NOTIFICATIONS), vibration (VIBRATE) | To alert you before an event. The notification shows the event title. | On-device only. |
| Exact alarms (SCHEDULE_EXACT_ALARM), boot receiver (RECEIVE_BOOT_COMPLETED) | To fire notifications at the chosen time and restore schedules after a reboot. | On-device only. |
| Reading sync settings (READ_SYNC_SETTINGS) and requesting a calendar sync | To ask your calendar account to refresh so the latest events are read. | The sync traffic is performed by your calendar account's sync adapter (for example Google Calendar), not by this app. The app does not change your automatic-sync settings. |

## 3. What the app does not do

No accounts, ads, usage analytics, crash reporting, or sale or sharing of data with third parties. None of these SDKs are included. Device logs may contain minimal diagnostic information such as the calendar account type, never event titles or account names.

## 4. Third-party services

Google Play services (Google LLC) carries the phone-to-watch transfer and is governed by Google's privacy policy. Calendar account sync is governed by your calendar provider's terms and policy.

## 5. Deletion

The developer holds no data, so there is nothing to delete on our side. Clear the app's data or uninstall the app to remove on-device data. You can revoke permissions in device settings at any time.

## 6. Children

The app collects no information, so all users are treated the same.

## 7. Changes

When this policy changes, this page will be updated with a revision date and a summary of changes. Material changes (for example, starting to collect or transmit data) will be announced with the app update.

## 8. Contact

Subspace Craftworks hello@subspace-craftworks.jp
