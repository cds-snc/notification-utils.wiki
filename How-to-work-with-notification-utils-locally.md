# How to work with notification-utils locally

notification-utils is a repo shared as a dependency between notification-admin and notification-api.

## How to update notification-utils

1. Bump the version number in pyproject.toml (under [tool.poetry])
1. Push up your changes and do a PR review / merge as normal
1. Tag the merge commit with your new version:
    1. Checkout / update main
    1. Example: `git tag -a 42.0.0 -m "42.0.0"`
1. Push up the tag:
    1. git push origin --tags
1. Update notification-admin and notification-api requirements-app.txt with the new notification-utils version number
    1. Run `make freeze-requirements` and `pip install` on admin and api
1. Update `renovate` : https://github.com/cds-snc/notification-utils/blob/main/.github/actions/waffles/requirements.txt

## How to run notification-utils locally

Four methods:

* Install as a local dependency
* Modify virtualenv files directly
* As a mount in a devcontainer
* As a volume in a docker image

### Install as a local dependency

_Best when: You need to test code changes in both notification-admin and notification-api_

Pip allows you to install dependencies from local directories. This means we can change the code in our local notifications-utils repo, and then install that code directly into the admin and api projects to test before pushing anything to github.

Process
* Comment out the existing install in both requirements-app and requirements.txt (they need to match for tests to work) It looks like this: 
  `git+https://github.com/cds-snc/notifier-utils.git@42.1.4#egg=notifications-utils==42.1.4`
* Find the absolute path to your local notification-utils directory and add it as a line in both requirements-app.txt and requirements.txt. Example: `file:///Users/USERNAME/Code/Notification/notification-utils#egg=notifications-utils==42.1.0`
* Run `pip3 install -r requirements.txt --no-cache-dir`
    * The flag makes sure pip pulls the modified files from the directory, instead of using the cached copy from the last time you installed. Important if you’ve made changes but haven’t changed the version number.
    * For good measure, I like to delete the notification utils folders within the virtual environments dependencies before running the install command every time. It helps force a reinstall when the version number hasn’t changed between installs). See image below

![image](https://user-images.githubusercontent.com/805567/201999376-5f1c38d1-2868-4599-a3cf-8d0ae79af88b.png)

* You’ll need to re-do these steps every time you make changes to notification-utils in order to pull in the most recent code.

### Modify virtualenv files directly

_Best when: You are only testing changes in one downstream repo (notification-admin or notification-api)_

In VS Code, you can drill down into the definition of utils code, and it will bring you to the installed dependency files within your virtual environment. You can make changes to these files and they will be reflected in Notify.

You’ll need to copy any changes into your notification-utils local repo to commit / push.

### As a mount in a devcontainer

Modify your `devcontainer.json` file to add :

```json
"mounts": [
       "source=/Users/USERNAME/projects/notification-utils,target=/nutils,type=bind,consistency=cached"
   ]
```

Now you can uninstall the current package and use this to install the new one:

```sh
pip install /nutils
```

### As a volume in a docker image

Under Services -> Dev -> Volumes, add: 

```sh
- /Users/USERNAME/projects/notification-utils:/nutils:cached
```

Full example:

```yaml
services:
 dev:
   build:
     context: ..
     dockerfile: .devcontainer/Dockerfile
   environment:
     SQLALCHEMY_DATABASE_URI: postgresql://USER:PW@db/notification_api
     SQLALCHEMY_DATABASE_TEST_URI: postgresql://USER:PW@db/test_notification_api
     REDIS_URL: redis://redis:6380
   volumes:
     - ..:/workspace:cached  
     - /Users/USERNAME/projects/notification-utils:/nutils:cached
  …
```

Now you can uninstall the current package and use this to install the new one:

```sh
pip install /nutils
```

See this article for more details:
https://code.visualstudio.com/remote/advancedcontainers/add-local-file-mount

