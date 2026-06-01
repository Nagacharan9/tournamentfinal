# TODO
- [x] Add numeric (random but numeric) user UID column to DB schema
- [x] Implement UID generation helper (unique 8–10 digit numeric string) and backfill existing users

- [x] Update all user insertion paths to populate `uid` (register, admin seed, bot creation, etc.)
- [x] Update auth/profile/admin responses to include `uid`
- [x] Quick smoke test: register/login and verify `uid` exists and is unique

