# Easy TimePro → ERPNext attendance sync

A small Flask app that pulls attendance punches from **Easy TimePro** and adds them to **ERPNext** (HRMS) as Employee Checkins. Settings and sync history are kept in a local SQLite file, and a web page shows what was pushed and what failed.

## What it does

- Pulls punches from Easy TimePro, either on a schedule (auto sync), when you press **Sync now**, or when Easy TimePro pushes them to the app's `/api/punches` URL.
- Saves every punch in SQLite first, then pushes it to ERPNext. If ERPNext is down or rejects a punch, nothing is lost: failed punches are retried on every later sync, or one by one with the **Retry** button.
- Skips punches ERPNext already has, so pulling the same range twice is safe.
- Web pages: **Dashboard** (counts, failed punches, latest syncs), **Punches** (search, status and date filters, CSV download), **Sync history**, and **Settings**.

## Requirements

- Python 3 (tested on 3.14)
- ERPNext with the **HRMS** app (the app creates Employee Checkins through the standard `/api/resource/Employee Checkin` call)
- An ERPNext API key and secret for a user who can create Employee Checkins
- Each Employee has the Easy TimePro employee code in a field (default `attendance_device_id`) and the serial number of the machine in a second field (default `custom_device_id`, label **Device ID**)

## Run it

Linux or macOS:

    python3 -m venv .venv
    .venv/bin/pip install -r requirements.txt
    .venv/bin/python app.py

Windows:

    py -3 -m venv .venv
    .venv\Scripts\pip install -r requirements.txt
    .venv\Scripts\python app.py

Then open http://localhost:5000 and fill in **Settings**:

| Setting | Meaning |
|---|---|
| Easy TimePro address, username, password | Where punches are pulled from |
| Start syncing from | First sync pulls from this date. Changing it re-pulls from the new date |
| ERPNext address, API key, API secret | Where Employee Checkins are created |
| Employee field with the punch code | The Employee field that holds the Easy TimePro code (default `attendance_device_id`) |
| Employee field with the device id | The Employee field that holds the machine's serial number (default `custom_device_id`) |
| Auto sync, run every N minutes | Scheduled syncing |
| Re-read the last N days | Each sync also re-reads N days before the last sync (default 1), to catch punches that reached Easy TimePro late, for example from a machine that was offline. Set it to at least the number of days a machine can stay offline. Stored punches are skipped, so nothing is pushed twice. 0 turns it off |

Use **Save and test connections** to check both logins.

**Last successful sync** and **Last pull from Easy TimePro** are shown in Settings too. They are read only.

### Start with Windows

Right-click `install_windows.bat` and choose **Run as administrator**. It creates the virtual environment, adds a startup task (`AttendanceSync`) that runs `start_server.bat` at every boot, opens port 5000 in the firewall and starts the server. Server output goes to `app.log`. To remove it: `schtasks /Delete /TN AttendanceSync /F`.

## Easy TimePro format

The app reads punches in this shape (keys are case-insensitive):

    {"EMP_CODE": "1234", "FIRST_NAME": "XYZ", "PUNCH_DATETIME": "04-03-2024 09:00:00",
     "PUNCH_STATE": "Check In", "TERMINAL_SN": "Gate-1"}

`PUNCH_DATETIME` is `DD-MM-YYYY HH:MM:SS`. States ending in "In" (Check In, Break In, Overtime In) become IN, the rest become OUT. A punch is identified by employee code, time and type, so the same punch is never stored twice.

## Device id

The device id of a punch is the machine's serial number, `TERMINAL_SN`. Nothing else is used: if the punch has no `TERMINAL_SN`, the device id is empty. Before a punch is pushed, the app looks for an **Active** Employee whose punch-code field equals `EMP_CODE` **and** whose device-id field equals `TERMINAL_SN`, so the Employee's **Device ID** must hold the machine's serial number exactly. The same value is sent as `device_id` of the Employee Checkin. The device id of every punch is shown in the **Device** column of the Punches list.

To pull from the server, the app uses `POST /jwt-api-token-auth/` for a token and `GET /iclock/api/transactions/` with `start_time`, `end_time` and `page` parameters. These paths follow the ZKBio Time style API and may differ on your version. If so, change `fetch_punches` in `app.py`.

To receive punches instead, point Easy TimePro at the URL shown in **Settings** (`/api/punches?token=...`) and POST a JSON list.

## Shift Types (Last Sync of Checkin)

In **Settings → Shift Types to update**, the Shift Types of the ERPNext site are listed as soon as the page opens (the ERPNext address, API key and secret must be saved; **Save and load shifts** refreshes the list, and if ERPNext cannot be reached the last list stays). Select one or more (Ctrl+click) and press **Save**. After a sync in which every punch reached ERPNext, the app reports the start time of that sync (the `end_time` it asked Easy TimePro for) to Frappe's `kintech_hrms.api.v1.device_sync.report_sync` for each selected shift, as `easytimepro:<shift>`. Frappe moves the shift's **Last Sync of Checkin** only as far as the oldest report of all its apps and machines (for example Mantra), and never backwards.

The time reported is the sync time, or the oldest **last activity** of the Easy TimePro machines (`/iclock/api/terminals/`) if that is older, so a machine that has not sent its punches for days is not missed. If a machine has no last activity (or none is listed), nothing is reported and the run's note says why. Unticking a shift and saving removes this app's `easytimepro:<shift>` row from Frappe's Device Sync, so it stops holding that shift back.

Shifts are updated only in a sync in which at least one punch was actually pushed to ERPNext. A sync with no new punches leaves **Last Sync of Checkin** as it is. Also nothing is updated if the pull or a push failed, a punch was unreadable, or no shift is selected. A failed update shows in the run's note and `app.log`; the next sync tries again. The API user needs the HR Manager (or System Manager) role. The time is this PC's local time, so the PC's time zone must match the ERPNext site's.

## Tests

    python test_app.py

## Notes

- The site has no login. Run it on a trusted network only.
- API keys and passwords are saved in plain text in `attendance.db`, which is not part of the repository.
- The ERPNext and Easy TimePro logos in `static/` belong to their owners and are used only to label the two systems.

## Receive punches by POST
`POST /api/punches?token=<token>` (or header `X-Token`; the token is shown in Settings) with a JSON list, or `{"data": [...]}`, of punches in the Easy TimePro format. Keys are case-insensitive.

- Required: `EMP_CODE` and `PUNCH_DATETIME` (or `PUNCH_TIME`).
- `PUNCH_STATE` (or `LOG_TYPE`) must be `IN` or `OUT` here. Anything else makes the punch unreadable. The pull from Easy TimePro itself still understands its codes (`Check In`, `Break Out`, `0`..`5`).
- Optional: `LATITUDE` (`LAT`, -90 to 90) and `LONGITUDE` (`LNG`, `LON`, `LONG`, -180 to 180). They are stored, shown in the Punches list and CSV, and sent to ERPNext, which fills in the Geolocation and checks the Shift Location radius when "Allow geolocation tracking" is on in HR Settings.
- A punch is matched only to an Active Employee with that code and that device id. Unknown or inactive codes, or a wrong serial number, show as Failed and are retried on every sync.
- The reply is `{"received": n, "new": n, "unreadable": n}`.

## License

[MIT](LICENSE)
