# Drago Project Backend

The administration module of Drago Project: the `Backend` presenters under `/admin`, a basic layout, the
dashboard page and the `admin.js`/`admin.scss` entry point. Feature packages add their pages to it.

[![PHP version](https://badge.fury.io/ph/drago-ex%2Fproject-backend.svg)](https://badge.fury.io/ph/drago-ex%2Fproject-backend)
[![Tests](https://github.com/drago-ex/project-backend/actions/workflows/tests.yml/badge.svg)](https://github.com/drago-ex/project-backend/actions/workflows/tests.yml)
[![Coding Style](https://github.com/drago-ex/project-backend/actions/workflows/coding-style.yml/badge.svg)](https://github.com/drago-ex/project-backend/actions/workflows/coding-style.yml)

## Requirements

- PHP >= 8.3, < 9
- [Drago Project](https://github.com/drago-ex/project)

## Installation

```bash
composer require drago-ex/project-backend
```

[Project Tools](https://github.com/drago-ex/project-tools) copies the files of the package into the project,
where you adapt them. It adds the entry point `assets/admin.js` + `admin.scss`, so build the assets again
(`npm run vite:build`).

## Usage

The route `[<lang>/]admin/<presenter>/<action>` is added by `Backend/8.conf.neon`; the dashboard is
`:Backend:Admin:default`. Presenters of the module extend `App\Presentation\Backend\BackendPresenter`.

For the full administration (a sidebar menu, a navbar with the search, notifications and the user menu, a
dashboard and toasts), add [Drago UI](https://github.com/drago-ex/drago-ui); the sign-in comes with
[Project Auth](https://github.com/drago-ex/project-auth).

## Permissions

Every presenter is checked by the ACL. The rules are in `Backend/Admin/acl.neon`: the resource `Backend:Admin`,
open to everyone, so the bare module works without sign-in. [Project Auth](https://github.com/drago-ex/project-auth)
replaces the file and leaves the administration to the administrator; a guest then goes to its sign-in page.

The same file describes the privileges (`permissionLabels`) for the permissions page of [Project Permission](https://github.com/drago-ex/project-permission).
