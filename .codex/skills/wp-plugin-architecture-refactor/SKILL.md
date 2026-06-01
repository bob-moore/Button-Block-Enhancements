---
name: wp-plugin-architecture-refactor
description: "Use when refactoring Bob Moore's WordPress plugins to the Button Block Enhancements architecture: PHP-DI Main/Controller bootstrapping, Module package injection, Providers, Transformers, Services, Composer embedding, fixed asset handles, root-level tooling, release packaging, and clean Composer exports."
compatibility: "WordPress 6.9+, PHP 8.2+. Filesystem-based agent with Composer, PHPCS, PHPStan, PHPUnit, and optional WordPress build tooling."
---

# WP Plugin Architecture Refactor

## Goal

Refactor WordPress plugins toward the Button Block Enhancements architecture:

- `Main` owns configuration and the PHP-DI container.
- `Controller` registers all WordPress hooks via PHP-DI method injection.
- `Module` provides injected package context for filters/actions.
- `Providers` expose assets, data, integrations, and source collections.
- `Transformers` alter rendered markup or data payloads.
- `Services` provide reusable infrastructure such as path/url resolution and asset loading.

Use this skill when the user asks to migrate, modernize, standardize, or refactor one of Bob's plugins to this architecture.

## Inspect First

Before editing, gather:

- main plugin file and plugin header
- `composer.json` autoload/autoload-dev/scripts
- current hook registration locations
- existing service-like classes
- render filters, markup mutation, or data transformation code
- asset build outputs and `.asset.php` files
- package/release files: `.gitattributes`, readmes, build scripts, updater code
- test/tooling layout: `phpcs.xml`, `phpstan.neon`, `phpunit.xml`, `phpunit/`

Prefer existing project conventions unless they conflict with this architecture.

## Target Structure

Use this shape where practical:

```text
inc/
  Main.php
  Controller.php
  Module.php
  definitions.php
  Providers/
  Services/
  Transformers/
```

Keep the main plugin file thin: load Composer autoload, configure `Main`, mount it, and handle updater/bootstrap-only behavior.

The main plugin file should also be idempotent and release/dev aware:

- check `class_exists( Main::class, false )` before requiring Composer autoloaders and throw a clear `RuntimeException` if another copy of the package already loaded
- keep the scoped autoloader check conditional so local development can run before dependencies are scoped
- require the normal Composer autoloader after the optional scoped autoloaders
- import bundled updater classes normally for development, then patch that root plugin file during the release build so the release ZIP references the scoped updater class
- gate bootstrap/updater `error_log()` calls behind `defined( 'WP_DEBUG' ) && WP_DEBUG`
- add short comments explaining each safeguard so future maintainers understand why the checks exist

## Container Pattern

`Main` should:

- accept config overrides such as `cache`, `cache_dir`, `container_class`, `package`, `path`, and `url`
- default `package` to the plugin slug with underscores for hooks/filters
- default `path` and `url` to the package root
- call `$builder->useAttributes( true )`
- load `inc/definitions.php`
- add scalar config definitions deliberately; prefer late `$container->set( 'path', ... )` and `$container->set( 'url', ... )` for install-specific values that differ between release build time and runtime
- mount `Controller`
- optionally support compiled containers for production/release builds
- allow a shipped compiled container to be used from a read-only plugin directory when it is readable
- generate a compiled container only when the cache directory exists and is writable, or can be created with `wp_mkdir_p()`

`definitions.php` should use `DI\autowire()` for classes in `Controller`, `Providers`, `Services`, and `Transformers`.

## Module Injection

Use method injection for package context:

```php
#[Inject( [ 'package' => 'package' ] )]
public function setPackage( string $package ): void
{
    $this->package = trim( Utilities::slugify( $package ) );
}
```

Use the injected package for filters and actions that should inherit the host plugin namespace when embedded via Composer.

Do not use the injected package for WordPress script/style handles owned by the dependency package.

## Hook Registration

Put hook registration in `Controller` only. Use injected dependencies:

```php
#[Inject]
public function registerFilters(
    Transformers\Icons $icons,
    Transformers\Colors $colors,
    Providers\Icons $icon_provider,
): void {
    add_filter( 'render_block_core/button', [ $icons, 'renderBlock' ], 10, 2 );
    add_filter( "{$this->package}_icon_families", [ $icon_provider, 'provideIconFamilies' ] );
}
```

Avoid scattered `add_action()` and `add_filter()` calls in providers, services, or transformers unless the existing plugin architecture makes centralization unsafe.

## Layer Naming

- `Providers`: supply assets, icon families, integrations, config-derived values, or source data.
- `Transformers`: change rendered markup, arrays, REST payloads, or other content flowing through filters.
- `Services`: reusable infrastructure with narrow responsibilities.

Use `Transformers`, not `Processors`, for render/content mutation classes.

## Asset Loading

Centralize asset registration in services:

- `FilePathResolver` resolves package-relative filesystem paths.
- `UrlResolver` resolves package-relative URLs.
- `AssetLoader` reads `.asset.php` metadata.
- `ScriptLoader` registers/enqueues scripts.
- `StyleLoader` registers/enqueues styles and block styles.

Use relative asset paths such as `build/editor.js` so loaders can find `.asset.php` dependencies and versions.

Asset dependency filters may use the injected package:

```php
apply_filters( "{$this->package}_script_dependencies_{$handle}", $dependencies )
```

## Fixed Handles

For Composer-embedded packages, hardcode package-owned WordPress asset handles so they do not collide with the host plugin's handles:

```php
protected const EDITOR_SCRIPT_HANDLE = 'button-block-enhancements-editor';
protected const EDITOR_STYLE_HANDLE  = 'button-block-enhancements-editor-styles';
protected const BLOCK_STYLE_HANDLE   = 'button-block-enhancements-styles';
```

Adapt the prefix to the package being refactored. Keep filters/actions package-injected; keep handles package-owned.

## Composer Embedding

For packages intended to work as Composer dependencies:

- constructor/config docs should tell host plugins to pass the dependency package root path and URL
- avoid assuming the main plugin file is the package root
- allow host containers to provide explicit `constructorParameter()` values while preserving attributes/autowiring
- document the PHP-DI parent-container pattern: require the dependency package's `inc/definitions.php`, merge definitions into the parent container, override `FilePathResolver`/`UrlResolver`, then resolve the dependency `Controller` without booting its `Main`
- document the non-PHP-DI pattern: require Composer autoload, instantiate dependency `Main`, pass explicit `path` and `url`, and call `mount()`
- keep generic scalar config keys intentional and document collision risks when embedded in another container
- only include namespaces in `extra.wpify-scoper.source-namespace-patches` when source files directly reference those namespaces after scoping; for PHP-DI this is usually `DI\\`, plus `Bmd\\GithubWpUpdater` when the main plugin file imports the updater, not `Psr\\Container\\` unless project source typehints or imports PSR container symbols directly

## Tooling Layout

Prefer root-level tool configs:

```text
composer.json
phpcs.xml
phpstan.neon
phpunit.xml
phpunit/
```

Composer scripts should include:

```json
"phpsniff": "./vendor/bin/phpcs ./inc -v --standard='./phpcs.xml'",
"phpstan": "./vendor/bin/phpstan analyze -c ./phpstan.neon --memory-limit=2048M",
"phpunit": "./vendor/bin/phpunit --configuration ./phpunit.xml --verbose",
"test": [ "@phpsniff", "@phpstan", "@phpunit" ]
```

If moving PHPUnit from `tests/phpunit/` to `phpunit/`, update bootstrap paths. From `phpunit/bootstrap.php`, load Composer with:

```php
require_once dirname( __DIR__ ) . '/vendor/autoload.php';
```

## Composer Exports

Use `.gitattributes` to keep Composer installs clean. Exclude development-only files and root declaration files:

```gitattributes
.codex/              export-ignore
.github/             export-ignore
.gitattributes       export-ignore
cache/               export-ignore
composer-deps.json   export-ignore
composer-deps.lock   export-ignore
composer.lock        export-ignore
Dockerfile.build     export-ignore
/*.d.ts              export-ignore
node_modules/        export-ignore
package-lock.json    export-ignore
package.json         export-ignore
src/                 export-ignore
scripts/             export-ignore
tests/               export-ignore
phpunit/             export-ignore
phpcs.xml            export-ignore
phpstan.neon         export-ignore
phpunit.xml          export-ignore
```

Adjust entries to the package's actual runtime needs. Verify with:

```bash
git archive --worktree-attributes --format=tar HEAD | tar -tf -
```

## Release Packaging

For GitHub release zip workflows:

- keep release zip contents explicit in `composer.json` or the existing build script
- scope bundled runtime dependencies if the plugin ships as a standalone WordPress plugin
- exclude compiled container cache from Composer exports unless host projects manage the cache lifecycle
- update plugin header version, readmes, and changelog together
- build releases through Docker by default so the PHP runtime matches `composer.json` `config.platform.php`
- add `composer build-release:docker` and a `scripts/build-plugin-release-docker.sh` wrapper that reads the PHP version from `composer.json`
- run Composer from PHP with deprecation reporting suppressed for build tooling noise, and write a temporary `php.ini` for the release build
- copy `scoper.custom.php` into the release staging directory before running `wpify/scoper`, then remove it from the final ZIP
- patch source namespace references in both `inc/` and the root plugin bootstrap file, because updater imports usually live in the bootstrap
- if PHP-DI compiled containers are shipped, add a `scoper.custom.php` patcher for PHP-DI's `ObjectCreationCompiler.php` string literal that emits `ObjectCreator::setPrivatePropertyValue()`; handle both single-backslash and escaped-double-backslash literal forms
- rebuild the compiled container inside the staging directory after scoping, passing placeholder `path` and `url` values and then setting runtime `path`/`url` through the container
- remove build-only Composer files from the final ZIP: `composer-deps.json`, `composer-deps.lock`, `composer.json`, `composer.lock`, and `scoper.custom.php`
- support release exclude globs such as `*.map` and `*.psd`; verify source maps and design files are absent from the ZIP
- inspect vendored packages in the ZIP for accidental tests/docs; fix owned dependency `.gitattributes` at the dependency source when possible instead of pruning dependency internals from each consuming plugin

## Local Environment And Playground

For `.wp-env.json`:

- use `"plugins": [ ".", "https://downloads.wordpress.org/plugin/query-monitor.latest-stable.zip" ]` when possible
- use `lifecycleScripts.afterStart` with `wp-env run cli wp ...`; do not call the host machine `wp` directly from the lifecycle script
- set `WP_DEBUG`, `WP_DEBUG_LOG`, `SCRIPT_DEBUG`, `WP_DEVELOPMENT_MODE`, `WP_ENVIRONMENT_TYPE`, and any plugin-specific Playground constants needed by demo providers
- activate Query Monitor and the plugin in `afterStart` when the normal `wp-env` plugin mounting does not activate them automatically

For Playground:

- make demo-mode detection work in Playground and `wp-env` when intentional, for example with an `IS_PLAYGROUND` config constant or a `playground.wordpress.net` host check
- verify the blueprint installs the latest release ZIP, activates the plugin, imports demo content, and shows the expected demo classes/data

## Documentation

Update `README.md` and `readme.txt` to describe:

- standalone plugin bootstrap
- Composer dependency usage
- required dependency root path and URL arguments
- `Controller + Providers + Transformers + Services`
- fixed asset handles versus inherited package filters/actions
- clean Composer export behavior

## Verification

Run the repo's available checks after refactoring:

```bash
composer dump-autoload
composer run test
```

If the plugin has JavaScript/CSS assets, run the established build command too. Inspect renamed namespaces with `rg "Processors|Transformers|processor|transformer"` and leave `WP_HTML_Tag_Processor` references intact.

Before release, also verify:

- `composer build-release:docker`
- `unzip -l <plugin>.zip` contains exactly the expected distributable root and no build-only root files
- the compiled container references scoped PHP-DI classes where expected
- two copies of the release artifact cannot fatal with an unhelpful Composer redeclare; the main plugin bootstrap should stop early with a clear duplicate-runtime exception
- GitHub Actions lint paths are scoped to runtime PHP files, usually `./inc`, while the main plugin file is linted separately only when its header/docblocks match the standard
