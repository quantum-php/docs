# Quantum PHP Framework Documentation

[![Quantum](https://quantumphp.io/quantum-logo.png)](https://quantumphp.io)

## Quantum PHP Framework

Quantum is a lightweight, high-performance PHP framework built with simplicity, modularity, and developer experience in mind. Designed for both beginners and professionals, it allows rapid development of web applications using a clean and expressive syntax.

[![Build](https://github.com/quantum-php/framework/actions/workflows/tests.yml/badge.svg)](https://github.com/quantum-php/framework/actions/workflows/tests.yml)[![Coverage](https://codecov.io/gh/quantum-php/framework/branch/master/graph/badge.svg)](https://codecov.io/gh/quantum-php/framework)[![Code quality](https://scrutinizer-ci.com/g/quantum-php/framework/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/quantum-php/framework)[![License](https://img.shields.io/github/license/quantum-php/framework)](https://github.com/quantum-php/framework/blob/master/LICENSE)[![Latest version](https://img.shields.io/packagist/v/quantum/framework)](https://packagist.org/packages/quantum/framework)
[![FOSSA Status](https://app.fossa.com/api/projects/git%2Bgithub.com%2Fquantum-php%2Fdocs.svg?type=shield)](https://app.fossa.com/projects/git%2Bgithub.com%2Fquantum-php%2Fdocs?ref=badge_shield)
***

## Welcome

This repository contains the official documentation for the **Quantum PHP Framework**.

The goal of this documentation is to help you move from first installation to a clear understanding of how the framework is structured, how its core pieces fit together, and how to build real applications with confidence.

If you are new to the framework, the best path is:

1. [Introduction](v3.0/getting-started/introduction.md)
2. [Installation](v3.0/installation.md)
3. [Quickstart](v3.0/getting-started/quickstart.md)
4. [Project Structure](v3.0/getting-started/project-structure.md)

This path is designed for developers who want both a fast start and a clearer understanding of the framework.

***

### Requirements

The current Quantum 3.x baseline requires:

- PHP 8.2 or newer
- Composer
- PHP extensions: `pdo`, `curl`, `json`, `simplexml`, `fileinfo`, `openssl`, `bcmath`

Optional integrations may also require extra packages or extensions such as `redis`, `memcached`, `zip`, `dom`, or `twig/twig`.

If you are upgrading older projects, do not assume PHP 7.4 remains supported. The current framework and starter project require the PHP 8 runtime line.

***

### Getting Started

Creating a new Quantum project now does more than install dependencies.

When you run:

```bash
composer create-project quantum/project my-project
```

the starter project also runs its post-create setup commands to prepare a usable local app. That setup currently:

- creates `.env` from `.env.example`
- generates an `APP_KEY`
- installs the single-author Web demo, a small blog in the `Web` module (see [The demo project](v3.0/getting-started/demo.md))
- publishes DebugBar assets

After that, the normal next step is still:

```bash
cd my-project
php qt serve
```

***

### Overview

Quantum is a modern MVC/HMVC framework that provides the core tools needed to build scalable web applications. Whether you're building APIs, websites, or admin panels, Quantum gives you full control without unnecessary complexity.

***

### Features

- MVC & HMVC architecture
- Powerful routing with support for RESTful routes
- Built-in authentication & CSRF protection
- Modular structure with organized services and modules
- Environment-based configuration system
- Templating system with escaping and layout support
- File uploads, storage and file system abstraction
- Mailer integration
- Multiple database adapter support (Idiorm, SleekDB)
- Flexible caching system with multiple drivers (File, Database, Redis, Memcache)
- Simple and extendable testing setup
- Localization and translation support
- CLI tools for rapid scaffolding and dev tasks
- JWT support for APIs

***

### Modular by Design

Modules are fully isolated packages within the project (`/modules`) that can contain their own controllers, models, views, and routes. Great for building reusable features like blog, shop, dashboard, and other feature-focused application areas.

You can scaffold a demo module using:

```bash
php qt install:demo
```

If you want a deeper conceptual explanation of the framework itself, continue with [Introduction](v3.0/getting-started/introduction.md).

***

## Documentation focus

The current documentation effort is focused on building a strong foundation first.

That means the early priority is to make sure new developers can:

- install the framework
- run a project locally
- understand the project structure
- understand the role of routing, controllers, views, and modules
- develop a clear picture of how Quantum applications are organized

***

### Contributing

Contributions are welcome. If you have suggestions for improving the framework or its documentation, feel free to open an issue or submit a pull request.

***

### License

Quantum PHP Framework is open-source and licensed under the [MIT license](https://raw.githubusercontent.com/quantum-php/framework/refs/heads/master/LICENSE).
