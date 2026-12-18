# Royal Emerald configuration template

Publish these five JSON files in a repository you control. The Android app reads the files
from the repository's raw HTTPS URL. All contents of a public GitHub repository are public.
Do not place private keys, credentials, or confidential material here.

- **surahs.json**: 114 ordered entries with id, name, arabic, verses and url.
- **reciter.json**: display name, Arabic name, recitation style, optional HTTPS artwork URL and credits.
- **app_config.json**: display name and feature visibility.
- **announcements.json**: optional informational notices retrieved during launch/resume and manual refresh.
- **update.json**: optional notice about a newer app version with a Google Play Store URL.

Example announcement object inside the announcements array (use your own dates and message):

```json
{
  "id": "welcome-2026-01",
  "enabled": true,
  "title": "Welcome",
  "message": "Thank you for listening. The complete Quran catalogue is available.",
  "publish_at": "2026-12-01T00:00:00Z",
  "expires_at": "2027-01-31T23:59:59Z",
  "action_label": "",
  "action_url": ""
}
```

Announcements are dismissible and each ID is remembered on the device. Use a new ID for a
new notice. Empty dates mean no date restriction. Dates must include a timezone.
GitHub files do not provide immediate push notifications to closed applications.

Use only media you are authorized to stream. The Al-Minshawi collection is supplied as a
sample, and permission and individual URL playback have not been independently verified.
