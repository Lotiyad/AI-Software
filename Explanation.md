# Explanation

## What was the bug?

When `oauth2_token` was a raw dict (e.g. from JSON deserialization) instead of an `OAuth2Token` instance, the client did not refresh the token and did not set the `Authorization` header. API requests with `api=True` were sent without authentication.

## Why did it happen?

The refresh condition only checked:
- `not self.oauth2_token` (None)
- `isinstance(self.oauth2_token, OAuth2Token) and self.oauth2_token.expired` (expired OAuth2Token)

A dict is truthy and not an `OAuth2Token`, so both branches were false and `refresh_oauth2()` was never called. The header-setting logic only runs for `OAuth2Token` instances, so the dict case fell through with no header.

## Why does your fix actually solve it?

The fix adds `not isinstance(self.oauth2_token, OAuth2Token)` to the refresh condition. Now any non-`OAuth2Token` value (including dicts) triggers a refresh. After refresh, `oauth2_token` is a valid `OAuth2Token`, so the header is set correctly.

## What's one realistic case / edge case your tests still don't cover?

A token that is an `OAuth2Token` instance but with `expires_at` in the past (expired) and a timezone-naive `datetime.now()` comparison edge case: if the system clock is skewed or the token uses a different timezone, the `expired` property could behave unexpectedly. The tests use `time.time()` and fixed timestamps, not real clock-dependent expiry.
