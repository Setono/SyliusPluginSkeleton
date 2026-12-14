# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Setono Sylius Plugin Skeleton — the template Setono's Sylius plugins are created from. PHP 8.3+, Symfony 6.4/7.4, Sylius 2.3+. After cloning, run `php init` to interactively rename all placeholder names (Acme/Example) to your vendor/plugin names. It also replaces this file with a short `CLAUDE.md` for the new plugin, which links here.

This file holds the plugin conventions for Sylius 2. Every plugin built from the skeleton follows it, and so does the skeleton itself. Names below use the skeleton's placeholders (`AcmeSyliusExamplePlugin`, `acme_sylius_example`): read them as the plugin's own. A plugin's own `CLAUDE.md` holds only what is specific to that plugin, and lists each deliberate difference from these conventions, with its reason, under "Deviations from the plugin skeleton". Any other difference is drift: bring the plugin in line.

## Commands

```bash
# Install dependencies
composer install

# Tests
composer phpunit                             # run all tests
vendor/bin/phpunit --testsuite=unit          # unit tests only (no kernel, no database)
vendor/bin/phpunit --testsuite=functional    # functional tests (boot tests/Application)
vendor/bin/phpunit tests/path/ToTest.php     # run a single test file
vendor/bin/phpunit --filter it_does_something # run a single test method

# Static analysis
composer analyse                             # PHPStan (level max)

# Coding standards
composer check-style                         # ECS check (sylius-labs/coding-standard)
composer fix-style                           # ECS auto-fix

# Other quality tools
vendor/bin/rector process --dry-run          # check code modernization
vendor/bin/composer-dependency-analyser      # check dependency usage (see Quality Gates before acting on a local run)
vendor/bin/infection                         # mutation testing
symfony lsp:check                            # Symfony-aware diagnostics for the plugin and its test app (needs Symfony CLI >= 5.20)
composer validate --strict                   # validate composer.json
composer normalize --dry-run                 # check composer.json normalization
git check-attr export-ignore -- <path>       # is the path left out of the dist archive?
git archive HEAD | tar -t                    # list what the last commit's dist archive ships

# Test application (run from the repository root)
tests/Application/bin/console <command>
tests/Application/bin/console assets:install --symlink  # link the plugin's public/ into the test app
(cd tests/Application && yarn install && yarn build)   # build assets
(cd tests/Application && symfony server:status)         # check before starting a second server
(cd tests/Application && symfony serve -d)              # serve the test app
```

The Sylius admin of the test application is at `/admin` with username `sylius` and password `sylius`.

## Architecture

This is a Symfony bundle structured as a Sylius 2 plugin, with `config/`, `templates/` and `translations/` at the repository root:

- `src/AcmeSyliusExamplePlugin.php` — Bundle class using `SyliusPluginTrait`; `getPath()` returns the repository root
- `src/DependencyInjection/` — Extension (loads `config/services.php`) and Configuration
- `config/services.php` — Service definitions
- `config/routes.yaml` / `config/routes_no_locale.yaml` — Route loaders, delegating to `config/routes/` (admin/shop contexts)
- `templates/` — Twig templates
- `translations/` — Translation files
- `tests/Unit/` — Unit tests (e.g. `tests/Unit/DependencyInjection/` for the DI extension)
- `tests/Functional/` — Functional tests that boot the test application
- `tests/Application/` — Full Symfony/Sylius app used for functional testing (Kernel, config, database)
- `.symfony-lsp.json` — Points `symfony lsp:check` at the repository root and names the test application's kernel

## Workflow

- Before each commit, run `vendor/bin/rector process`, `composer fix-style`, `composer analyse` and `composer phpunit` and fix what they flag. Run Rector before ECS, because the two can disagree on formatting and ECS has the last word. Don't commit on top of failures, and never weaken a gate to get green: no PHPStan baselines, no lowered thresholds, no `--no-verify`.
- Pull requests target the branch they change, so always pass `--base` to `gh pr create`.
- Merge pull requests with a merge commit (`gh pr merge --merge --delete-branch`), not a squash.
- Commit subjects are imperative, sentence case and describe the outcome ("Require gedmo/doctrine-extensions ^3.22.2"), without Conventional Commit prefixes. The body explains why and links upstream issues or PRs.
- When behaviour that users see changes (new features, configuration keys, removed UI), update `README.md` to describe the current state, with the reason for any design decision users would otherwise trip over. The plugin ships no Flex recipe, so the README documents every installation step.
- When a change requires plugin users to act during an upgrade (renamed or removed classes, services, templates, config keys or translation keys, changed defaults), document it in `UPGRADE.md` under the relevant "Upgrading from X to Y" section. Changes users don't act on get no entry: dev tooling, listener priorities, new translation keys and internal refactoring.
  - A section opens with the new requirements (the PHP, Symfony and Sylius floors) and closes with one `Removed | Replacement` table of every removed or renamed class, service, template and translation key, the part users read most.
  - A changed default is a deliberate pick of what most users want. Its entry gives the old value, the new one and the setting that keeps the old behaviour.
  - A new major removes and renames outright, with no backward-compatibility layer such as deprecated aliases or re-exported classes.
- `.gitattributes` export-ignores every root-level file and directory that only serves development (tool configs, docs, `tests/`), so the dist archive holds only what the plugin needs at runtime. When you add, rename or remove one, update `.gitattributes` in the same change, and check it with the `git check-attr` command under [Commands](#commands).
- **Keeping this file current:** a skeleton change that changes how plugins are built updates this file in the same change. A convention settled while working in a plugin becomes a change to this file too, and the plugin change goes ahead without waiting for it.
- **Both Sylius lines:** the skeleton keeps one branch per Sylius major, `1.14.x` for Sylius 1 and `2.3.x` for Sylius 2, and each holds a full `CLAUDE.md`. The branches never merge, so a convention that holds on both Sylius lines is changed on both branches.

## Add when needed

The skeleton leaves these out. A plugin adds each one the first time a task needs it.

- **Browser tests:** install [playwright-php/playwright-symfony](https://github.com/playwright-php/playwright-symfony) with the plugin's first UI change (see [UI verification](#ui-verification)), and use it rather than Panther or a JavaScript Playwright suite.
  - Run `composer require --dev playwright-php/playwright-symfony`, then `vendor/bin/playwright-install chromium` (its default browser). It installs the Playwright server, a Node module, into `vendor/playwright-php/playwright/bin/`, so run it again whenever Composer reinstalls that package. Until then every browser test fails with "The Playwright server is not installed" or "Cannot find module 'playwright'".
  - Register `Playwright\Symfony\PlaywrightSymfonyBundle::class => ['test' => true]` in `tests/Application/config/bundles.php`.
  - Tests extend `Playwright\Symfony\Test\PlaywrightTestCase`. Put them in `tests/Browser/` with a `browser` testsuite in `phpunit.xml.dist`.
  - The test's own kernel handles the browser's requests, with no web server, so a test sees the data it creates. Install the database-writes bundle below along with it.
  - **Bundle assets:** the asset bridge serves only the URL prefixes in `playwright.assets.prefixes` (default `/assets`, `/build` and `/_framework/ux`). When the plugin ships files in `public/`, add `/bundles` to the list in `tests/Application/config/packages/playwright.yaml`. Before the suite runs locally, copy the files with `tests/Application/bin/console assets:install`, and copy them again after they change; in CI the action below copies them. This is the one place the test application copies assets instead of linking them: the bridge serves only files whose real path is inside the test app's `public/`, so a `--symlink` install serves nothing.
  - **CI:** add a `browser-tests` job to `.github/workflows/build.yaml`.
    - Its one step is `setono/sylius-plugin/functional-tests@v2` with `testsuite: "browser"` and `browsers: "chromium"`. The action sets up the test application (MySQL, Node, `yarn build`, schema and fixtures), copies the bundles' public files into it, installs Chromium with its system packages and runs the suite.
    - Pass `testsuite: "unit,functional"` to the `code-coverage` job, which installs no browsers.
- **Database writes in tests:** install `dama/doctrine-test-bundle` so each test runs in a transaction that is rolled back.
  - Register `DAMA\DoctrineTestBundle\DAMADoctrineTestBundle::class => ['test' => true]` in `tests/Application/config/bundles.php`, and its PHPUnit extension (`<bootstrap class="DAMA\DoctrineTestBundle\PHPUnit\PHPUnitExtension"/>`) in `phpunit.xml.dist`.
  - The bundle needs savepoints, and without them the container doesn't compile. Sylius 2.3 allows DBAL 3, where savepoints are opt-in, and DBAL 4, where they are always on and DoctrineBundle 3 rejects the `use_savepoints` key. So the test application's `config/packages/doctrine_savepoints.php` sets `use_savepoints: true` only on DBAL 3.
- **Doctrine in services:** require `setono/doctrine-orm-trait`. Inject `ManagerRegistry` and use `Setono\Doctrine\ORMTrait` instead of injecting `EntityManagerInterface` or `ObjectManager`: the registry finds the right manager for each entity when the application has several. In tests, the manager the registry double returns is an `EntityManagerInterface` double, because `getManager()` asserts that type.
- **Composite services** (several implementations behind one interface, collected by tag): require `setono/composite-compiler-pass` and register its compiler pass in the bundle's `build()`.
- **Batch processing:** for work over a large table, require `ocramius/doctrine-batch-utils` and iterate with its `SimpleBatchIteratorAggregate`, which flushes and clears the entity manager after each batch, so memory stays flat. Read-only work uses `SelectBatchIteratorAggregate`, which clears without flushing.

## Code Style & Design

- `declare(strict_types=1)` on every PHP file.
- Classes are `final` by default; stateless services are `final readonly`. Resource models, repositories and other deliberate extension points are not final.
- Full type declarations on properties, parameters and return types. Use constructor property promotion and native enums instead of sets of constants.
- Every service has an interface next to its implementation (`FooInterface` and `Foo`), and consumers depend on the interface. That makes every plugin service replaceable through its interface alias.
- Extend behaviour through decorators and composites (a new implementation tagged into the composite), not by adding conditionals to existing classes.
- Use `Webmozart\Assert\Assert` (with `webmozart/assert` in `require`) for runtime assertions and type narrowing, never PHP's native `assert()`, which `zend.assertions` switches off in production. The plugin's own exception classes are for domain errors.
- Plain data holders (DTOs, messages, events) may use public properties instead of getters and setters.
- Services that memoize per request implement `Symfony\Contracts\Service\ResetInterface` and are tagged `kernel.reset`, so long-running workers don't leak state.
- Comments explain why, not what, and that includes the why of non-obvious design decisions. A docblock earns its place by adding information to the signature, so `@param mixed $x`, `FormBuilderInterface<mixed>` or `@extends AbstractType<mixed>` stay out (see PHPStan under [Quality Gates](#quality-gates)). Never commit debug calls (`dump`, `dd`, `var_dump`, `print_r`, `exit`).
- Follow clean code and SOLID principles: small classes with one responsibility, composition over inheritance, meaningful names.
- Style is enforced by ECS using `sylius-labs/coding-standard`; Rector enforces PHP 8.3 level modernization. Code must run on the PHP floor in `composer.json` (8.3).
- Bundle naming follows the `{Vendor}Sylius{Name}Plugin` convention, and the DI extension alias uses snake_case (e.g., `acme_sylius_example`).

## Symfony

- **Service config:**
  - Services are configured in PHP, since Symfony 7.4 deprecates XML configuration ([UPGRADE-7.4.md](https://github.com/symfony/symfony/blob/v7.4.0/UPGRADE-7.4.md#dependencyinjection)). `config/services.php` imports one file per concern from `config/services/` (e.g. `config/services/provider.php`). Each file starts with `namespace Symfony\Component\DependencyInjection\Loader\Configurator;`.
  - Wire services explicitly with `service()` and `param()`. No autowiring, no autoconfiguration and no resource-based discovery in the plugin. The test application may autowire.
  - Service ids are the fully qualified class name, and the interface is registered as an alias of it. The ids Sylius generates for resources (`acme_sylius_example.factory.<resource>`) are the exception. An older snake_case id is renamed when a new major changes its service anyway, one at a time, because applications fetch and decorate services by id.
  - Services stay private, the default. A functional test gets a service from the test container by its own id, which works for any service the container keeps, so the plugin needs no public `test.*` alias.
  - Decorate with `service('.inner')` and an explicit priority, 100 unless there's a reason for another. Symfony applies the highest priority first, so a decorator the application adds at the default 0 wraps the plugin's and receives its result.
  - Call `registerForAutoconfiguration()` in the extension for the plugin's own extension-point interfaces, so implementations in the application get tagged.
  - When configuration switches a feature off, the extension doesn't load that feature's services, rather than the services checking an `enabled` flag at runtime.
- **Tagged services:** to inject every service with a tag, pass `tagged_iterator('<tag>')`. When the collection needs more, such as validating each service, custom keys or `add()` calls on a composite, collect it in a compiler pass (see Composite services under [Add when needed](#add-when-needed)).
- **Configuring other bundles:**
  - Do it in the extension's `prepend()`, with the configuration inlined as PHP arrays passed to `prependExtensionConfig()`. That covers Twig hooks, workflows and Messenger buses; grids are PHP classes (see [Sylius](#sylius)). Don't ship YAML that applications have to import, and don't read YAML from disk in `prepend()`. Check whether a bundle is installed with `$container->hasExtension('<alias>')`, not with `kernel.bundles`.
  - Prepended configuration adds new hookables, emails and workflows, but it can't change what Sylius' own config or the application sets: prepended configuration has the lowest precedence, so their values win without a warning, including a hookable's template and `enabled: false`. To change what Sylius sets, document the application config in the README, edit Sylius' service definition from a compiler pass (a hookable is `sylius_twig_hooks.hook.<hook>.hookable.<name>`), or use a runtime extension point such as a `sylius_mailer.email_modifier` service.
  - In prepended configuration, refer to models by interface or class name. Bundles resolve the `%parameters%` in their configuration as they load, in `bundles.php` order, and the plugin's own parameters only exist after its `load()`. When a plugin parameter is unavoidable, the plugin must be registered before the receiving bundle, and the README must say so. That never works for `framework` and `doctrine`, because their bundles are registered first.
- **Classes:**
  - Controllers are single-action invokable `*Action` classes.
  - Twig extensions only declare functions and filters. The work happens in a lazy runtime (`[FooRuntime::class, 'method']`, tagged `twig.runtime`).
  - Code that reacts to events lives in event subscribers (`src/EventSubscriber/`); Doctrine listeners go in `src/EventListener/Doctrine/`.
- **Forms:** a form type extension names the types it extends in `getExtendedTypes()`, and its `form.type_extension` tag has no `extended_type`: a tag's `extended_type` replaces what `getExtendedTypes()` returns, so the two would disagree without a warning.
- **Messenger:** move slow work to Messenger (`Message/Command/*`, `Message/Handler/*`). Messages carry ids rather than entities, and never secrets or personal data.
- **Workflows:** a `*Workflow` class holds the state and transition constants and a static config that the extension prepends into `framework.workflows`.
- **Validation and serialization** mapping lives in XML under `config/validation/` and `config/serialization/`, not in attributes or form options.
  - Validate with Symfony's own constraints (`File` with `mimeTypes`, `Image` with `maxSize`) in the `sylius` group, and write a custom constraint only for a rule Symfony has none for. Limits live in the constraints, not in plugin configuration: an application tightens them by adding its own constraints.
  - Keep Sylius' or Symfony's default message when it fits: it is already translated, so the plugin adds no keys for it.
- **Routes:**
  - Routes are YAML, named `acme_sylius_example_<section>_<resource>_<action>`.
  - Shop routes are prefixed with `/{_locale}`.
  - Admin routes are prefixed with `/%sylius_admin.path_name%`, which Sylius' admin firewall and access rule match through `sylius.security.admin_regex` ([AdminBundle config.yml v2.3.3](https://github.com/Sylius/Sylius/blob/v2.3.3/src/Sylius/Bundle/AdminBundle/Resources/config/app/config.yml#L9-L10)). Under a literal `/admin`, they fall outside both once an application changes the admin path.
  - Every file under `config/routes/` is imported from both `config/routes.yaml` and `config/routes_no_locale.yaml`.
- **Files:** YAML files use the `.yaml` extension.

## Sylius

- **Resources:**
  - When the plugin adds resources, extend `AbstractResourceBundle` and override `getConfigFilesPath()` to point at `config/doctrine/model`: its default, `getPath()` plus `/Resources/config/doctrine/model`, doesn't exist in this layout, and Doctrine then fails with "File mapping drivers must have a valid directory path". Register the resources from a `resources` node in the configuration tree, using `registerResources()` in the extension. A resource's `classes` node holds `model`, `controller`, `repository` and `factory`, with no `interface` node: the resource bundle maps each interface that only one model implements to that model by itself, and an explicit `interface` is deprecated.
  - A comment about a service the resource bundle generates calls it "registered by the resource bundle" instead of naming the bundle's internal classes.
  - When applications can add their own kinds of something the plugin handles (a new type of video, say), they add one by registering a resource. A compiler pass finds the kinds by scanning `%sylius.resources%` for the plugin's marker interface, instead of reading a list from the plugin's configuration. Each kind names itself through a static method on its model (`getType()`), and a form type extension per kind adds that kind's fields.
  - Name a property after what it holds (`html`, not `code`): Sylius uses `code` for resource codes throughout.
- **Factories:** never `new` a resource. Use the resource factory. When creation needs defaults, decorate `acme_sylius_example.factory.<resource>` with one class per resource: it implements a plugin interface that extends `FactoryInterface` with a narrowed `createNew()`, takes the decorated factory as its first argument and applies the defaults to what that factory creates. The resource's `factory` class stays Sylius' default, so a factory class the application configures still applies.
- **Forms:** resource form types extend `Sylius\Bundle\ResourceBundle\Form\Type\AbstractResourceType`, which takes the data class and the validation groups as constructor arguments. Declare the groups as the parameter `acme_sylius_example.form.type.<resource>.validation_groups` (`['sylius']`, the group the constraints use), as Sylius does with `sylius.form.type.product_image.validation_groups`, and pass it with `param()`. An empty list isn't "no validation": Symfony turns it into `null`, which makes the form inherit its parent's groups.
- **Admin collections:** a collection field in an admin form is a `Symfony\UX\LiveComponent\Form\Type\LiveCollectionType`, like the images in Sylius' `Sylius\Bundle\AdminBundle\Form\Type\ProductType` ([v2.3.3](https://github.com/Sylius/Sylius/blob/v2.3.3/src/Sylius/Bundle/AdminBundle/Form/Type/ProductType.php#L27-L34)). Sylius' admin ships no script that adds or removes `CollectionType` rows, so a plain `CollectionType` shows Add and Delete buttons that do nothing.
  - Give it `block_name: 'entry'` and `entry_options` with `'label' => false`, and render each row's `button_delete` and the collection's `button_add` widgets, as `@SyliusAdmin/product/form/sections/media/` does. `LiveCollectionType` wires them to Live actions, with no JavaScript.
  - Live actions only work when the whole form is a Live Component, as the product form is. Elsewhere, add and remove rows with plain JavaScript (see JavaScript under [Sylius](#sylius)).
  - The entry model's setters accept `null`: adding a row re-binds the whole form, the new empty entry included, and a setter that rejects `null` throws `InvalidTypeException`. When the entry's interface isn't the plugin's, give the field an `empty_data` instead.
  - An entry field that depends on the parent gets the parent through `entry_options`, as `ProductType` passes the product to `ProductImageType`. A new row's form is built before the parent's adder sets the back-reference, so a `PRE_SET_DATA` listener that reads the parent from the entry gets `null`.
- **Grids:**
  - Each admin grid is an invokable PHP class with `#[AsGrid(resourceClass: '%acme_sylius_example.model.<resource>.class%', name: self::NAME)]`, registered with the `sylius.invokable_grid` tag. Its interface holds the `NAME` constant, as in Sylius core. Type-hint `Sylius\Component\Grid\Builder\GridBuilderInterface`.
  - Require `sylius/grid-bundle: ^1.16`. It deprecates array grids, and it's the first version that resolves the `%parameter%` resource class, so grids, unlike prepended configuration, need no particular bundle order.
  - Applications customise a PHP grid with a grid mutator (`GridMutatorInterface` plus `#[AsGridMutator(grid: …)]`), because YAML doesn't merge into it. The README of a plugin that ships a grid says so.
- **Templates:**
  - Admin and shop templates are injected through Twig hooks, prepended under `sylius_twig_hooks`.
  - Admin menu entries come from a listener on `sylius.menu.admin.main`.
  - Template directories and file names are snake_case.
  - Shop templates use Bootstrap 5 and `ux_icon('tabler:…')` icons, like Sylius' own shop.
  - Templates rely on the setup the README documents, without `is defined` or null guards for it: a guard turns a missed setup step into a page that silently lacks the feature.
- **JavaScript:** admin and shop JavaScript is plain JavaScript in `public/`, with no build step and no Stimulus controllers, so applications never import plugin assets or rebuild theirs.
  - `assets:install`, which Symfony Flex applications run on `composer install`, copies `public/` to `public/bundles/<bundle>/`, where `<bundle>` is the bundle class name in lowercase.
  - Load a script with a `<script>` tag using `asset('bundles/<bundle>/…')`, in a template hooked into the pages that need it. Use a page's own hook (e.g. `sylius_admin.product.update#javascripts`) over `sylius_admin.base#javascripts` or `sylius_shop.base#javascripts`, which load on every page.
  - Attach event listeners to `document` rather than to elements, so they keep working after a Live Component re-renders its part of the page.
  - The test application installs them with `assets:install --symlink`, so edits to `public/` show without copying again. Browser tests are the exception (see Browser tests under [Add when needed](#add-when-needed)).
- **Extending core entities:** ship an interface plus a trait that carries `#[ORM\…]` attributes, so an attribute-mapped entity needs nothing else, rather than a listener that maps associations onto the application's entity. The trait uses attributes because ORM 3 no longer reads docblock annotations ([doctrine/orm 3.0.0 UPGRADE.md](https://github.com/doctrine/orm/blob/3.0.0/UPGRADE.md#bc-break-removed-annotationdriver)). The README shows how to add both to the application's entity and gives the XML mapping for an application that maps it in XML. The test application uses the trait.

## Doctrine

- Plugin models are mapped in XML (`config/doctrine/model/*.orm.xml`) as `<mapped-superclass>`; the resource bundle turns them into entities. Table names are `acme_sylius_example__<entity>`, where `<entity>` is the model's full short name in snake_case (`LoyaltyProgram` → `acme_sylius_example__loyalty_program`).
- **Models:**
  - A property with no meaningful default is nullable and defaults to `null`, and its getter returns the nullable type. Use no sentinel values such as `''`, `'unknown'` or `new \DateTimeImmutable()`. A `NOT NULL` column is still fine: the factory, form or service that creates the entity fills it before the flush.
  - Constructors only initialize collections, which would otherwise be `null`. They set no other defaults, which belong to whatever creates the entity (see Factories under [Sylius](#sylius)), and take no services: entities hold state, services hold behaviour.
  - `createdAt` and `updatedAt` are set by Gedmo Timestampable (`<gedmo:timestampable on="create"/>` and `on="update"` in the mapping), never by hand.
  - Associations, and the methods and factories around them, are typed to the interfaces (`ChannelInterface`), which `resolve_target_entities` maps to the application's classes, as Sylius does.
- **Single-table inheritance:** each class's discriminator key comes from its model's static `getType()`, not from a map in the plugin. A `loadClassMetadata` listener that builds the map replaces only the default entries, keeps the ones other listeners added, and throws when two classes claim one key.
- **Database independence:** `src/` works on every database Doctrine supports, because applications run MySQL, MariaDB, PostgreSQL and others. Handle database conditions through DBAL's portable exceptions (`UniqueConstraintViolationException`, `DeadlockException`, `LockWaitTimeoutException`, `RetryableException`) and ORM features such as `LockMode`, and accept the edge cases those don't map. Driver error codes and vendor SQL stay out of `src/`; tests may rely on the test application's MySQL.
- **Schema and data changes:** plugins ship no migrations. Applications generate the plugin's schema changes with `doctrine:migrations:diff`, and the README and `UPGRADE.md` say so. A shipped migration would have to detect tables the application's own migrations created, couldn't read the application's config, and would need a variant per database platform.
  - When a new major changes existing data, ship an idempotent console command for it (`…:upgrade-from-2x`) with a `--dry-run` option, test it in the functional suite, and document running it as a deploy step in `UPGRADE.md`. It runs through the plugin's own services on any platform, and it can run again after the application's config changes.
  - The generated diff fills a new column on existing rows. When that implicit value would be wrong, the mapping declares a database default.
- After mapping changes, run `tests/Application/bin/console doctrine:schema:validate`. CI validates the schema against MySQL.

## Testing

- **Every change ships with tests.**
  - Unit tests for logic. Add functional tests when behaviour can only be seen with the kernel or the database. When a change has both surfaces (a service and an admin page), cover both.
  - Test code that is coupled to Doctrine or other infrastructure (repositories, queries, batch processing) functionally, with real entities in the test application's database, rather than mocking the entity manager or class metadata.
  - Test how services work together (tags, compiler passes, decoration) through the kernel, not a container built by hand.
  - Test both the happy path and the edge cases.
  - Assert values and outcomes, not just that methods were called, so mutation testing can kill mutants.
- **Layout:** tests are split into PHPUnit suites, not groups, because CI's jobs and Infection pick tests by suite. `tests/Unit/` mirrors `src/` and never boots the kernel or touches the database. `tests/Functional/` boots `tests/Application` and runs against MySQL, with fixtures loaded in CI. A test that needs the database or built assets gets them from CI's setup, which starts MySQL and runs `yarn build`; the test application expects both rather than tolerating their absence.
- **Data:** a functional or browser test creates the entities it checks through the Sylius factories, and the database-writes bundle (see [Add when needed](#add-when-needed)) rolls them back. It finds anything else it needs in the fixtures (a channel, a product, a customer) by a property, never by id. Third-party data a test reads (a list or a database file) is a small committed fixture, not a download.
- **Conventions:**
  - Mark tests with the `#[Test]` attribute and name them in snake_case BDD style: `it_does_something` or `it_should_do_something_when_condition_is_met`.
  - Use `self::assert…()`. Data providers are `public static`.
  - **Use Prophecy for all test doubles** (`ProphecyTrait` and `$this->prophesize()`), never PHPUnit's `createMock()` or `createStub()`.
  - Prophecy doesn't fill in default arguments: a call `$foo->bar()` doesn't match `$foo->bar(false)->shouldBeCalled()`. Prophesy each call as the code makes it, or use `Argument::cetera()`.
  - Prophecy binds a non-static closure passed to `will()` to the object prophecy, so `$this` inside it is the `ObjectProphecy`, not the test ([CallbackPromise, prophecy v1.27.0](https://github.com/phpspec/prophecy/blob/v1.27.0/src/Prophecy/Promise/CallbackPromise.php#L52-L54)). Make the closure static, and give it what it needs from the test through local variables rather than `$this`.
- **What to use for each kind of class:**
  - DI extension: `Matthias\SymfonyDependencyInjectionTest\PhpUnit\AbstractExtensionTestCase`.
  - Configuration: `Matthias\SymfonyConfigTest\PhpUnit\ConfigurationTestCaseTrait`.
  - Kernel and web tests: call `restore_exception_handler()` in `tearDown()`.
  - Constraint validators: `ConstraintValidatorTestCase`.
- **Console commands:** follow https://symfony.com/doc/current/console.html#testing-commands.
  - **Functional tests:** extend `KernelTestCase` and create `new Application($kernel)`, using the FrameworkBundle `Application`, with the kernel from `self::bootKernel()`, or from `self::getContainer()->get('kernel')` asserted as `KernelInterface` when the test already booted it. Don't pass `self::$kernel`: Symfony 6.4 types it `KernelInterface` in a docblock and 7.4 as `?KernelInterface`, so PHPStan reports passing it as is on 7.4 and narrowing it first on 6.4 ([KernelTestCase v6.4.30](https://github.com/symfony/framework-bundle/blob/v6.4.30/Test/KernelTestCase.php#L33-L36), [KernelTestCase v7.4.0](https://github.com/symfony/framework-bundle/blob/v7.4.0/Test/KernelTestCase.php#L31)). Get the command with `$application->find('<command name>')` and run it with `CommandTester::execute()`.
  - **Unit tests:** construct the command with Prophecy doubles and pass it to `new CommandTester($command)`.
  - **Arguments and options:**
    - Pass options with two dashes, e.g. `'--dry-run' => true`. `InputOption::VALUE_NONE` options take `true`, and array options take an array.
    - Answer interactive questions with `$commandTester->setInputs([...])`.
  - **Assertions:**
    - Use `$commandTester->assertCommandIsSuccessful()` and assert on `getDisplay()`.
    - Pass `['capture_stderr_separately' => true]` to `execute()` when testing stderr or `section()` output.
  - **Console events:** `CommandTester` doesn't dispatch them. To test events, or the application as a whole, use `ApplicationTester`, and call `$application->setAutoExit(false)` first.
  - **Symfony 8.1:** `KernelTestCase::runCommand()` and its `ExecutionResult` are the recommended way from Symfony 8.1. The plugin's Symfony floor is 6.4, so use `CommandTester` until that floor reaches 8.1.
- **Form types:** follow https://symfony.com/doc/current/form/unit_testing.html. Test the plugin's own form types; built-in and third-party types need no tests.
  - Extend `Symfony\Component\Form\Test\TypeTestCase`. Create forms through `$this->factory->create(FooType::class, $model)`, never by instantiating the type.
  - Start with a test that the type compiles: class inheritance, `buildForm()` and option resolution.
  - Submit with `$form->submit($formData)` and assert `$form->isSynchronized()`, which is false only when a data transformer failed. Then compare the model with an `$expected` object built from `$formData`.
  - Test custom view variables through `createView()` and `$view->vars`.
  - Cover several form conditions with a data provider rather than copies of the same test.
  - **Types with constructor dependencies:**
    - Create the doubles with Prophecy in `setUp()` before calling `parent::setUp()`, because that call builds the factory from `getExtensions()`.
    - Return the type instance from `getExtensions()` in a `PreloadedExtension`.
  - **Other extensions:**
    - Only the `CoreExtension` is loaded by default. Return other extensions from `getExtensions()`, e.g. `ValidatorExtension` when the type uses validator options such as `invalid_message`; otherwise the test fails with an `InvalidOptionsException`.
    - Return additional types, type extensions and type guessers from `getTypes()`, `getTypeExtensions()` and `getTypeGuessers()`.
  - **`EntityType`:** types that use it need the `DoctrineOrmExtension` with a `ManagerRegistry` double. When that isn't practical, extend `KernelTestCase` and create the form with the `form.factory` service.
  - **Validation:** don't test it in form tests. It's applied by a listener that isn't active in the test case, and it depends on the validation configuration. Test the constraints directly with `ConstraintValidatorTestCase`.
  - **Form themes:** extend `Symfony\Bridge\Twig\Test\FormLayoutTestCase`.

### UI verification

- Cover every UI change (templates, Twig hooks, forms, grids, flash messages, styling) with a browser test in `tests/Browser/` (see Browser tests under [Add when needed](#add-when-needed)). Test both what renders and how it behaves, e.g. submit the form.
- Before reporting the work as done, take a screenshot of each page the change touches with `$page->screenshot()` and look at it.
- The unit and functional suites, PHPStan and ECS don't catch broken hooks, missing JavaScript or layout regressions. Twig hook wiring fails silently, so only the rendered page shows that it works.

Writing browser tests that pass on every run:

- **Waiting:** the test's PHP process serves the page's requests only while it is inside a Playwright call. Wait through Playwright: `waitForLoadState()`, `waitForResponse()`, `waitForFunction()` and `expect()` from `Playwright\Testing`. A `usleep()` stalls the page, because nothing answers its requests while PHP sleeps.
  - After `visit()`, call `$page->waitForLoadState('networkidle')` before the first fill or click, so Bootstrap and the Live components have bound their handlers.
  - A changed field re-renders its Live form, and a submit during the re-render can abort. Run the change inside the wait, then wait until the form is idle:

    ```php
    $page->waitForResponse('**/_components/**', ['action' => 'document.querySelector(\'[data-test-label="de_DE"]\').blur()']);
    $page->waitForFunction('() => null === document.querySelector("[data-controller~=live][busy]")');
    ```

  - Enter values with `fill()`, `pressSequentially()` or `check()`, after the waits above. A re-render keeps a value only if the Live form saw its `input` or `change` event, so a value set through `evaluate()`, or before the handlers were bound, is replaced by the server's.
  - After a submit, wait for its result, such as `expect($page->locator('[data-test-sylius-flash-message-type="success"]'))->toBeVisible()`. A rejected form comes back on the same URL, so wait for the rejection, `$page->waitForFunction('() => 422 === performance.getEntriesByType("navigation")[0].responseStatus')`, before checking its errors.
  - Bootstrap scrolls smoothly to an anchor. After clicking a link to `#id`, wait until the target has arrived, e.g. by its `getBoundingClientRect().top`.
- **Redirects:** the browser never receives a redirect. playwright-symfony answers the redirecting request with an empty 204 and then navigates to the target, and on a busy CI runner that navigation can cancel the 204 before Chromium reports it ([playwright-server.js](https://github.com/playwright-php/playwright/blob/v1.6.0/bin/playwright-server.js#L148-L153) and [core.js](https://github.com/playwright-php/playwright/blob/v1.6.0/bin/lib/core.js#L221-L249), playwright-php/playwright v1.6.0). Assert a redirect by its request event, and wait for responses only from the final URL.
- **Uploads:** a native `multipart/form-data` submit reaches the kernel with an empty file, because playwright-symfony answers requests through Chromium's request interception ([playwright-php/playwright-symfony#70](https://github.com/playwright-php/playwright-symfony/issues/70)). A form the browser suite uploads through sends its file with `fetch()` and `FormData`, and still works as a plain form post without JavaScript.
- **Data:** clear the entity manager after creating the data and before the page reads it. The page then loads translatable entities through Doctrine, which sets the locale their translations are read in; one still in the identity map has none, and the page fails with "No locale has been set". To check out as a logged-in customer, give the cart its customer with `setCustomerWithAuthorization()`, because the cart context ignores a customer's cart that a guest created.
- **Hooks:** elements a test needs get a hook through `{{ sylius_test_html_attribute('name', value) }}`, never a raw `data-test-*` attribute.
- **Assets:** a file outside the bridge's prefixes is a 404 that fails no test on its own, so assert that an image has loaded (`naturalWidth > 0`) before measuring it.
- **Locating:** Bootstrap moves an open modal to the end of the page, so locate it from the page (`.modal.show`), not from the row that opened it. `allInnerTexts()` isn't supported; read several texts with `$page->locator($selector)->evaluateAll('elements => elements.map(element => element.textContent.trim())')`.
- **Screenshots:** pass `$page->screenshot()` an absolute path, because the Playwright server resolves a relative one against its own working directory. `['fullPage' => true]` cuts the fixed admin sidebar short; for a whole page, enlarge the viewport with `setViewportSize()` instead. Don't name a test method `screenshot()`, which `PlaywrightTestCase` already has.

## Quality Gates

- **PHPStan** runs at level max with the Symfony, Doctrine, PHPUnit and Prophecy extensions, without a baseline. Fix errors rather than ignore them.
  - A docblock that would only say `mixed` stays out (see [Code Style](#code-style--design)). When PHPStan then reports `missingType.generics`, `missingType.iterableValue` or `missingType.parameter`, or reports `trait.unused` for a trait meant for the application's entities, ignore that identifier for the whole project in `phpstan.neon` rather than writing the docblock or an inline ignore.
  - Any other unavoidable ignore is scoped to the error identifier and the line, with a comment saying why.
  - Narrow what a container or service locator's `get()` returns with a stub file (`stubFiles` in `phpstan.neon`), not a local `@var`.
  - `phpstan.neon` has no `symfony.consoleApplicationLoader` or `doctrine.objectManagerLoader`. Both boot the test application, which the static-code-analysis job can't, because it removes `sylius/sylius` before installing. On the lowest dependencies, a console loader would also crash PHPStan: `symfony/translation` up to 6.4.2 builds its `PhpAstExtractor` with php-parser 4's `ParserFactory::create()`, which PHPStan's own php-parser 5 lacks, and Sylius allows translation 6.4.0 ([symfony/symfony#53453](https://github.com/symfony/symfony/pull/53453)). Without the loaders, phpstan-symfony types a command's `getOption()` and `getArgument()` as `mixed`, which the command narrows, and phpstan-doctrine reads only attribute mapping, so it doesn't check the XML-mapped models; `doctrine:schema:validate` in CI does.
- **Rector** `--dry-run` must be clean; CI fails otherwise.
- **ECS** checks the test application's own PHP files (`Kernel.php`, `config/bootstrap.php`), which PHPStan and Rector skip, so `ecs.php` skips only what is generated or installed there.
- **Code coverage** must be at least 90%, for the project and for the lines each change adds or modifies (`codecov.yml`). Like the Infection thresholds, the targets only go up and have no tolerance below them. The unit and functional suites both count, because CI measures coverage against the test application's database and fixtures. Browser tests don't count. Check coverage locally with `vendor/bin/phpunit --testsuite=unit,functional --coverage-text` (needs pcov or Xdebug, and the test application's database for the functional suite).
- **Infection** runs only the `unit` suite (`testFrameworkOptions` in `infection.json5`), because the mutation-tests job has no database, assets or browsers. `minMsi` and `minCoveredMsi` start at 90% and only go up: when tests raise the score, raise them in the same change, and never lower them to get a change through.
  - Every mutant counts, equivalent ones included: kill it, or let it count against the score. `infection.json5` ignores no mutator and no source code.
  - Infection runs without `--with-uncovered`, so it mutates only code the unit suite covers. Code that only functional tests reach (a repository, a Doctrine listener) gets no mutants, so neither score drops.
  - That code escapes mutation testing, so put logic worth mutating in services the unit suite covers.
  - Infection runs only the tests that coverage credits with a line. A test whose call into a file only ever ends in an exception thrown out of it gets no line there, so a mutant it would kill can show as escaped. Apply such a mutant by hand and run the test before writing more tests for it.
- **composer-dependency-analyser** runs in CI with `require-dev` removed, so it sees the split `sylius/*` packages. Every package used in `src/` or `config/` must be in `require`, and every ignore needs a comment explaining why.
  - That includes each split Sylius package whose classes the code uses (`instanceof`, a type, `new`, a static call; a docblock-only use doesn't count).
  - It checks PHP extensions too: a class, function or constant from an extension (`ZipArchive`, `filter_var()`) needs its `ext-*` in `require` (`ext-zip`, `ext-filter`).
  - A `require` package the code uses only through configuration, never as a PHP symbol, is reported unused: remove it from `require` rather than ignoring it.
  - Act on CI's result. Locally, the require-dev `sylius/sylius` replaces the split packages, so the analyser reports them as shadow or unused dependencies, and ignores for that would never apply in CI. To reproduce CI, run it in a scratch clone after `composer config --unset require-dev` and `composer update`.
  - Only those `sylius/*` findings are local noise. Read the whole local output, never just its tail: a real finding prints among them, such as an `ext-filter` shadow dependency from `filter_var()`.
- **Dependencies:**
  - `require` lists each split Sylius package the code uses, never `sylius/sylius`, with the floor at the Sylius minor the branch targets (`sylius/core-bundle: ^2.3` on `2.3.x`): the test application runs only that minor, and the static-code-analysis and dependency-analysis jobs, which install without `sylius/sylius`, resolve exactly the floor on the lowest dependencies. `require-dev` pins `sylius/sylius` to one patch range (`~2.3.3`) for the test application, never to a union of ranges.
  - Allow only versions CI can install next to that pin: leave a major out rather than declare one the test application can't run.
  - When the plugin allows a Symfony major that isn't an LTS, CI's `symfony` axis lists each of its minors (`~8.0.0`, `~8.1.0`) until the LTS ships.
- **Dev-only version pins:**
  - They go in `require-dev`, never in `conflict`, so they don't affect projects installing the plugin.
  - Prefer a floor on the fixed package (e.g. `gedmo/doctrine-extensions: ^3.22.2`) over holding back other packages.
  - The commit explains why the pin exists and when it can go.
  - `symfony/var-exporter: ^6.4 || ^7.4`: var-exporter 8 has no lazy ghosts, so ORM 3 throws "Symfony LazyGhost is not available" unless native lazy objects are on, and DoctrineBundle 2, which Sylius 2.3 still allows, leaves them off. Without Flex's `extra.symfony.require`, nothing stops Composer from installing var-exporter 8 next to Symfony 7.4 on PHP 8.4. Sylius-Standard sets that key, so applications are safe, but a plugin isn't. CI holds Symfony to one minor through `SYMFONY_REQUIRE`, so it doesn't catch this. ([ProxyFactory, doctrine/orm 3.6.7](https://github.com/doctrine/orm/blob/3.6.7/src/Proxy/ProxyFactory.php#L156-L168), [doctrine/orm#12308](https://github.com/doctrine/orm/issues/12308))
- **Lowest dependencies:** before pushing dependency changes, sanity-check them with `composer update --prefer-lowest && composer analyse && composer phpunit`. That resolves more freely than CI. Each CI lane on the lowest dependencies holds Symfony to one minor through Symfony Flex's `SYMFONY_REQUIRE`, with Flex installed globally, and the plugin doesn't require Flex itself. To reproduce a lane, copy `composer.json` alone into a scratch directory and run `SYMFONY_REQUIRE='~7.4.0' composer update --prefer-lowest --prefer-stable` there, with a throwaway `COMPOSER_HOME` that has `symfony/flex` installed and allowed globally. The scratch copy leaves the checkout's `vendor/` as it is.
- **Composer:** run `composer normalize` after `composer require`. `composer validate --strict` must pass.

## Translations

Plugins built from this skeleton should be translated into the following locales (source locale is English):

- Nordic: Danish (`da`), Swedish (`sv`), Norwegian (`no`), Finnish (`fi`)
- Large EU: German (`de`), French (`fr`), Spanish (`es`), Italian (`it`), Dutch (`nl`), Polish (`pl`)
- Other common Sylius locales: Portuguese (`pt`), Czech (`cs`), Hungarian (`hu`), Romanian (`ro`), Ukrainian (`uk`)

Translation files live in `translations/` and follow Symfony's `<domain>.<locale>.yaml` naming, in the `messages`, `flashes` and `validators` domains. Keys are namespaced by the extension alias (`acme_sylius_example.ui.*`, `acme_sylius_example.form.*`).

Whenever you add, rename or remove a key, do it in every locale file in the same change, not just `en`. Keep brand names and `{{ placeholders }}` untranslated, and use `no` (not `nb`) for Norwegian: Symfony's translator falls back from both `nb` and `nn` to `no` ([parents.json, symfony/translation v7.4.0](https://github.com/symfony/translation/blob/v7.4.0/Resources/data/parents.json#L140-L141)).

## CI

CI uses the `setono/sylius-plugin/*@v2` composite actions. The `build` workflow runs on pull requests and on pushes to version branches only (`[0-9]+.x` and `[0-9]+.[0-9]+.x`), because an unfiltered push trigger runs every job twice on a pull request. Most jobs run a matrix of PHP 8.3/8.4/8.5 × Symfony ~6.4/~7.4 × lowest/highest dependencies. The jobs that build the test application's assets pass `node-version: "24"`, because the actions default to Node 20, which `@sylius-ui/admin` 2.3 rejects. The jobs are:

- **Backwards compatibility:** Roave BC check, pull requests only. The checker installs each side without a lock file, and Composer resolves `require-dev` along with `require`, so the `sylius/sylius` pin decides what both sides read. A change that moves the pin to a new Sylius minor can bring a new major of a shared dependency into the head side only, and the check then reports breaks in methods the plugin's interfaces inherit from it. Those breaks aren't the plugin's own.
- **Coding standards:** composer validate/normalize, ECS, Rector, `lint:yaml`, `lint:twig`, and `symfony lsp:check` (because `.symfony-lsp.json` exists). It passes `php-version: "8.3"`, because the action defaults to PHP 8.2, which can't install Sylius 2.3. `lsp:check` fails on a literal translation key that's in no catalogue of its domain (a `TranslatableMessage` with no domain is in `messages`) and on a message whose parameters don't match its translation's placeholders, tests included.
- **Dependency analysis.**
- **Static code analysis:** PHPStan.
- **Unit tests:** the `unit` suite.
- **Functional tests:** the same matrix, so the test application also boots on the lowest dependencies. Builds the assets, creates the MySQL schema, runs `doctrine:schema:validate`, loads the fixtures and runs the `functional` suite.
- **Mutation tests:** Infection on the `unit` suite, without a database. The action runs the latest Infection release that setup-php installs, not `vendor/bin/infection`.
- **Code coverage:** sets up the test application like the functional tests do (MySQL, assets, schema and fixtures), runs PHPUnit with pcov and uploads the coverage to Codecov. It runs every suite unless the job passes a `testsuite`, which takes a comma-separated list (`unit,functional`). Codecov's project and patch statuses fail below 90%.

Setup that every plugin's CI shares, such as starting MySQL, lives in the `setono/sylius-plugin` actions. When a job lacks something, such as a tool a new runner image dropped, fix it there in a pull request rather than in the plugin's workflow, and leave `runs-on` at `ubuntu-latest`. When touching a workflow, use the newest major of each action.
