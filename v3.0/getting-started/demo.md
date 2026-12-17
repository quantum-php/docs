# The demo project

A new project is easier to learn from when it already does something. The starter project comes with a small blog you can install with one command: posts with pictures, an author who can sign in and write, and, if you want, an API next to it. Read its code to see how a real Quantum module is put together, or remove it once you start your own.

`composer create-project quantum/project` installs it for you: one of its setup steps is `php qt install:demo --yes`, which installs the single-author Web demo.

## Choose what to install

Two options decide what you get:

- `--platform` names the demos to install, separated by a comma: `web`, `api` or `web,api`. The default is `web`.
- `--profile` chooses the authoring profile: `single` or `multi`. The default is `single`.

```bash
# the default: the single-author Web demo
php qt install:demo

# the Web and API demos with several authors and comments
php qt install:demo --platform=web,api --profile=multi
```

The platforms decide which modules are created:

| Platform | Module | Where it is served |
|---|---|---|
| `web` | `Web`, with its CSS, scripts and images | At the root of the site: `/posts`, `/signin`, `/my-posts` |
| `api` | `Api`, with its OpenAPI docs | Under `/api`: the posts at `/api/posts`, the docs at `/api/docs` |

The profile decides the data and which templates the modules come from:

| Profile | Templates | Users | Posts | Comments |
|---|---|---|---|---|
| `single` | `DemoWebSingle`, `DemoApiSingle` | 1 | 8, one page of the posts list | none |
| `multi` | `DemoWebMulti`, `DemoApiMulti` | 3 | 8 per user, 24 in all | 3 per post, each by a user other than the author |

The single-author demo is a personal blog: no sign-up and no comments, only its author signs in. The multi-author demo adds sign-up with account activation and comments.

A name the command does not know stops it before anything changes, for example ``Unknown platform `mobile`: use web or api`` or ``Unknown profile `team`: use single or multi``.

## Sign in to the demo

Every user the demo creates is an editor with the password `password`. The email addresses are made up anew on every install, so look them up in your database: in the `users` table, or with SleekDB, the default database of the starter project, in `shared/store/users`.

## What a run does

The demo replaces your data, so the command asks first:

```text
The operation will remove all previously created data and will create new dataset. Continue? [y/N]
```

Answer `y`, or pass `--yes` to skip the question. Then the steps run one after the other, each with its message in a progress bar:

1. **The modules.** For each chosen platform, API before Web, the module is generated from its template with `php qt module:generate`. The API demo then gets its OpenAPI docs with `php qt install:openapi Api`, so `/api/docs` works right away; see [OpenAPI resource generation](../cli/code-generation.md#openapi-resource-generation).
2. **Cleaning up uploads & rebuilding database.** The folders in `public/uploads` are removed with the files in them, and the database is emptied. With SleekDB the demo deletes the comments, posts and users with `comment:delete`, `post:delete` and `user:delete`. With MySQL, PostgreSQL or SQLite it runs the migrations up, rolls them all back with `php qt migration:migrate down --yes`, and runs them up again. The first run up gives a database that was never migrated its tables, so the rollback has something to roll back.
3. **The data.** The profile's steps create the users, their posts, the comments of the multi-author profile, and finally download the pictures: one avatar per user and one 640×480 photo per post, saved in `public/uploads/<user uuid>/`.

When a step fails, the demo stops there and shows the error of the command that failed. The modules come first, so a project that already has a `Web` module stops at the first step, before any data is removed: `module:generate` refuses to overwrite a module. To install the demo again, remove the module first: its folder in `modules`, its assets folder in `public/assets` and its entry in `shared/config/modules.php`.

## How the demo is built

The command itself is short: it puts together steps that live in four folders of the starter project's `shared` folder.

- `DemoSteps/DemoStep` is one step: the message shown in the progress bar and the action that runs.
- `DemoPlatforms` holds one class per platform. `WebPlatform` and `ApiPlatform` extend `DemoPlatform`, and their `steps()` return the steps that create the module.
- `DemoProfiles` holds one class per profile. `SingleAuthorProfile` and `MultiAuthorProfile` extend `DemoProfile`: `templateSuffix()` returns the end of the template names (`Single` or `Multi`), and `steps()` returns the seeding steps.
- `Seeders` holds the classes that create the data. Each extends `Seeder`, which gives it a Faker generator as `$this->faker`, and implements `process(SeedContext $context)`.

The seeders share one `SeedContext`, which passes on what the earlier ones created: `UserSeeder` adds the users, `PostSeeder` writes posts for each of them, `CommentSeeder` picks a commenter other than the post's author, and `ImageSeeder` downloads every picture the others queued with `addImage()` in one batch. The seeders create the records through the services of the starter project, such as `AuthService` and `PostService`.

The command maps the option values to the classes in two lists of `Shared\Commands\DemoCommand`: `PLATFORMS` and `PROFILES`. The steps of the chosen platforms run in the order of `PLATFORMS`, whatever order `--platform` names them in.

## Change or extend the demo

The demo is part of your project, so change it like any other code.

**Other amounts.** The numbers are constants of each profile: `USERS`, `POSTS_PER_USER` and, in `MultiAuthorProfile`, `COMMENTS_PER_POST`.

**A profile of your own.** Extend `DemoProfile`, choose the templates with `templateSuffix()`, and list the steps with the seeders you need. This profile gives the multi-author templates five authors with two posts each, and no comments:

```php
<?php

namespace Shared\DemoProfiles;

use Shared\Seeders\ImageSeeder;
use Shared\Seeders\SeedContext;
use Shared\DemoSteps\DemoStep;
use Shared\Seeders\PostSeeder;
use Shared\Seeders\UserSeeder;

class TeamProfile extends DemoProfile
{
    public function templateSuffix(): string
    {
        return 'Multi';
    }

    public function steps(SeedContext $context): array
    {
        return [
            new DemoStep('Generating users', fn () => (new UserSeeder(5))->process($context)),
            new DemoStep('Generating posts', fn () => (new PostSeeder(2))->process($context)),
            new DemoStep('Downloading images', fn () => (new ImageSeeder())->process($context)),
        ];
    }
}
```

Add it to `PROFILES` in `DemoCommand` as `'team' => TeamProfile::class`, then run `php qt install:demo --profile=team`.

**A seeder of your own.** Extend `Seeder`, read what you need from the `SeedContext` (`users()`, `posts()`), create your records, and add a step for it to a profile. Put it after the seeders whose data it uses.

**A platform of your own.** Extend `DemoPlatform`. Its `steps()` receives the template suffix and a callable that runs a `php qt` command in a new process, so a step can call `module:generate` with your own template. Add the class to `PLATFORMS`.
