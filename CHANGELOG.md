# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.1] - 2026-12-17

### Security

- Admin dashboard: the initial tab is now read from the rendered active tab
  button instead of echoing the request value into inline JavaScript, removing a
  reflected-XSS sink in `includes/class-admin-page.php`. An unknown `?tab=` value
  now falls back to the Status tab instead of rendering an empty panel.

## [1.0.0]

- Initial release.
