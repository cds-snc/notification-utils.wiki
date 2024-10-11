## How to update notification-utils

1. Bump the version number in pyproject.toml (under [tool.poetry])
1. Update waffles: https://github.com/cds-snc/notification-utils/blob/main/.github/actions/waffles/requirements.txt
1. Push up your changes and do a PR review / merge as normal
1. Tag the merge commit with your new version:
    1. Checkout / update main
    1. Example: `git tag -a 42.0.0 -m "42.0.0"`
1. Push up the tag:
    1. git push origin --tags
1. Update `pyproject.toml` in notification-admin and notification-api with the new notification-utils version number