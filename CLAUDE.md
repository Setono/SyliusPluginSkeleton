# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Setono Sylius Plugin Skeleton — the template Setono's Sylius plugins are created from. PHP 8.1+, Symfony 6.4, Sylius 1.14. After cloning, run `php init` to interactively rename all placeholder names (Acme/Example) to your vendor/plugin names. It also replaces this file with a short `CLAUDE.md` for the new plugin, which links here.

This file holds the plugin conventions for Sylius 1. Every plugin built from the skeleton follows it, and so does the skeleton itself. Names below use the skeleton's placeholders (`AcmeSyliusExamplePlugin`, `acme_sylius_example`): read them as the plugin's own. A plugin's own `CLAUDE.md` holds only what is specific to that plugin, and lists each deliberate difference from these conventions, with its reason, under "Deviations from the plugin skeleton". Any other difference is drift: bring the plugin in line.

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
vendor/bin/infection                         # mutation testing (on PHP 8.4, add --initial-tests-php-options="-d log_errors=0"; see Quality Gates)
symfony lsp:check                            # Symfony-aware diagnostics for the plugin and its test app (needs Symfony CLI >= 5.20)
composer validate --strict                   # validate composer.json
composer normalize --dry-run                 # check composer.json normalization
git check-attr export-ignore -- <path>       # is the path left out of the dist archive?
git archive HEAD | tar -t                    # list what the last commit's dist archive ships

# Test application (run from the repository root)
tests/Application/bin/console <command>
tests/Application/bin/console assets:install --symlink  # link the plugin's src/Resources/public/ into the test app
(cd tests/Application && yarn install && yarn build)   # build assets
(cd tests/Application && symfony server:status)         # check before starting a second server
(cd tests/Application && symfony serve -d)              # serve the test app
```

The Sylius admin of the test application is at `/admin` with username `sylius` and password `sylius`. The test application's assets need Node 20 or lower, because `@sylius-ui/frontend` 1.x declares `engines.node: ^14 || ^16 || ^18 || ^20` and Yarn refuses a clean install on a newer Node.

## Architecture

This is a Symfony bundle structured as a Sylius 1 plugin, with its configuration, templates and translations under `src/Resources/`:

- `src/AcmeSyliusExamplePlugin.php` — Bundle class using `SyliusPluginTrait`
- `src/DependencyInjection/` — Extension (loads `src/Resources/config/services.xml`) and Configuration
- `src/Resources/config/services.xml` — Service definitions
- `src/Resources/config/routes.yaml` / `src/Resources/config/routes_no_locale.yaml` — Route loaders, delegating to `src/Resources/config/routes/` (admin/shop contexts)
- `src/Resources/views/`, `src/Resources/translations/` and `src/Resources/public/` — Twig templates, translation files and JavaScript, each created with its first file
- `tests/Unit/` — Unit tests (e.g. `tests/Unit/DependencyInjection/` for the DI extension)
- `tests/Functional/` — Functional tests that boot the test application
- `tests/Application/` — Full Symfony/Sylius app used for functional testing (Kernel, config, database)
- `tests/PHPStan/` — The loaders PHPStan boots the test application with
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
  - It requires PHP 8.2, so the plugin raises its PHP floor to 8.2 in `composer.json` and drops 8.1 from CI's matrix in the same change.
  - Run `composer require --dev playwright-php/playwright-symfony`, then `vendor/bin/playwright-install chromium` (its default browser). It installs the Playwright server, a Node module, into `vendor/playwright-php/playwright/bin/`, so run it again whenever Composer reinstalls that package. Until then every browser test fails with "The Playwright server is not installed" or "Cannot find module 'playwright'".
  - Register `Playwright\Symfony\PlaywrightSymfonyBundle::class => ['test' => true]` in `tests/Application/config/bundles.php`.
  - Tests extend `Playwright\Symfony\Test\PlaywrightTestCase`. Put them in `tests/Browser/` with a `browser` testsuite in `phpunit.xml.dist`.
  - The test's own kernel handles the browser's requests, with no web server, so a test sees the data it creates. Install the database-writes bundle below along with it.
  - **Bundle assets:** the asset bridge serves only the URL prefixes in `playwright.assets.prefixes` (default `/assets`, `/build` and `/_framework/ux`). When the plugin ships files in `src/Resources/public/`, add `/bundles` to the list in `tests/Application/config/packages/playwright.yaml`. Before the suite runs, locally and in CI, copy the files with `tests/Application/bin/console assets:install`, and copy them again after they change. This is the one place the test application copies assets instead of linking them: the bridge serves only files whose real path is inside the test app's `public/`, so a `--symlink` install serves nothing.
  - **CI:** add a `browser-tests` job to `.github/workflows/build.yaml`. It runs MySQL, creates the schema and loads the fixtures like the `functional-tests` job. It sets up Node 20 with `actions/setup-node` (the test application's assets need 20 or lower, and Playwright needs 20 or higher) and builds the assets with `yarn install` and `yarn build`. Then it runs `assets:install` (when the plugin ships public files), `vendor/bin/playwright-install --with-deps chromium` and `vendor/bin/phpunit --testsuite=browser`. Limit the `code-coverage` job to `--testsuite=unit,functional`, because it installs no browsers.
- **Database writes in tests:** install `dama/doctrine-test-bundle` so each test runs in a transaction that is rolled back.
  - Register `DAMA\DoctrineTestBundle\DAMADoctrineTestBundle::class => ['test' => true]` in `tests/Application/config/bundles.php`, and its PHPUnit extension (`<extensions><extension class="DAMA\DoctrineTestBundle\PHPUnit\PHPUnitExtension"/></extensions>`) in `phpunit.xml.dist`.
  - The bundle needs savepoints, which DBAL 3, the version Sylius 1.14 requires, leaves off. So the test application's `config/packages/doctrine.yaml` sets `doctrine.dbal.use_savepoints: true`.
- **Doctrine in services:** require `setono/doctrine-orm-trait`. Inject `ManagerRegistry` (`<argument type="service" id="doctrine"/>`) and use `Setono\Doctrine\ORMTrait` instead of injecting `EntityManagerInterface` or `ObjectManager`: the registry finds the right manager for each entity when the application has several. In tests, the manager the registry double returns is an `EntityManagerInterface` double, because `getManager()` asserts that type.
- **Composite services** (several implementations behind one interface, collected by tag): require `setono/composite-compiler-pass` and register its compiler pass in the bundle's `build()`.
- **Batch processing:** for work over a large table, require `ocramius/doctrine-batch-utils` and iterate with its `SimpleBatchIteratorAggregate`, which flushes and clears the entity manager after each batch, so memory stays flat. Read-only work uses `SelectBatchIteratorAggregate`, which clears without flushing.

## Code Style & Design

- `declare(strict_types=1)` on every PHP file.
- Classes are `final` by default; stateless services are `final` with `readonly` promoted properties, because readonly classes need PHP 8.2. Resource models, repositories and other deliberate extension points are not final.
- Full type declarations on properties, parameters and return types. Use constructor property promotion and native enums instead of sets of constants.
- Every service has an interface next to its implementation (`FooInterface` and `Foo`), and consumers depend on the interface. That makes every plugin service replaceable through its interface alias.
- Extend behaviour through decorators and composites (a new implementation tagged into the composite), not by adding conditionals to existing classes.
- Use `Webmozart\Assert\Assert` (with `webmozart/assert` in `require`) for runtime assertions and type narrowing, never PHP's native `assert()`, which `zend.assertions` switches off in production. The plugin's own exception classes are for domain errors.
- Plain data holders (DTOs, messages, events) may use public properties instead of getters and setters.
- Services that memoize per request implement `Symfony\Contracts\Service\ResetInterface` and are tagged `kernel.reset`, so long-running workers don't leak state.
- Comments explain why, not what, and that includes the why of non-obvious design decisions. A docblock earns its place by adding information to the signature, so `@param mixed $x`, `FormBuilderInterface<mixed>` or `@extends AbstractType<mixed>` stay out (see PHPStan under [Quality Gates](#quality-gates)). Never commit debug calls (`dump`, `dd`, `var_dump`, `print_r`, `exit`).
- Follow clean code and SOLID principles: small classes with one responsibility, composition over inheritance, meaningful names.
- Style is enforced by ECS using `sylius-labs/coding-standard`; Rector enforces PHP 8.1 level modernization. Code must run on the PHP floor in `composer.json` (8.1).
- Bundle naming follows the `{Vendor}Sylius{Name}Plugin` convention, and the DI extension alias uses snake_case (e.g., `acme_sylius_example`).

## Symfony

- **Service config:**
  - Services are configured in XML, like Sylius 1's own bundles. `src/Resources/config/services.xml` imports one file per root folder under `src/` from `src/Resources/config/services/` (`src/Resolver/` → `services/resolver.xml`), and the extension loads it with `XmlFileLoader`.
  - Wire services explicitly with `<argument type="service" id="…"/>` and `%parameter%` arguments. No autowiring, no autoconfiguration and no resource-based discovery in the plugin. The test application may autowire.
  - Service ids are the fully qualified class name, and the interface is registered as an alias of it (`<service id="Acme\…\FooInterface" alias="Acme\…\Foo"/>`). The ids Sylius generates for resources (`acme_sylius_example.factory.<resource>`) are the exception. An older snake_case id is renamed when a new major changes its service anyway, one at a time, because applications fetch and decorate services by id.
  - Services stay private, the default. A functional test gets a service from the test container by its own id, which works for any service the container keeps, so the plugin needs no public `test.*` alias.
  - Decorate with `decorates="…"`, `<argument type="service" id=".inner"/>` and an explicit `decoration-priority`, 100 unless there's a reason for another. Symfony applies the highest priority first, so a decorator the application adds at the default 0 wraps the plugin's and receives its result.
  - Call `registerForAutoconfiguration()` in the extension for the plugin's own extension-point interfaces, so implementations in the application get tagged.
  - When configuration switches a feature off, the extension doesn't load that feature's services, rather than the services checking an `enabled` flag at runtime.
- **Tagged services:** to inject every service with a tag, pass `<argument type="tagged_iterator" tag="…"/>`. When the collection needs more, such as validating each service, custom keys or `add()` calls on a composite, collect it in a compiler pass (see Composite services under [Add when needed](#add-when-needed)).
- **Configuring other bundles:**
  - Do it in the extension's `prepend()`, with the configuration inlined as PHP arrays passed to `prependExtensionConfig()`. That covers template events (`sylius_ui`), grids (`sylius_grid`), state machine callbacks (`winzou_state_machine`), emails (`sylius_mailer`), workflows and Messenger buses. Don't ship YAML that applications have to import, and don't read YAML from disk in `prepend()`. Check whether a bundle is installed with `$container->hasExtension('<alias>')`, not with `kernel.bundles`.
  - Prepended configuration adds new template event blocks, grids, emails and callbacks, but it can't change what Sylius' own config or the application sets: prepended configuration has the lowest precedence, so their values win without a warning, including a block's template and `enabled: false`. To change what Sylius sets, document the application config in the README or edit Sylius' service definition from a compiler pass.
  - In prepended configuration, refer to models by interface or class name. Bundles resolve the `%parameters%` in their configuration as they load, in `bundles.php` order, and the plugin's own parameters only exist after its `load()`. When a plugin parameter is unavoidable, such as a grid's model class, the plugin must be registered before the receiving bundle, and the README must say so. That never works for `framework` and `doctrine`, because their bundles are registered first.
- **Classes:**
  - Controllers are single-action invokable `*Action` classes.
  - Twig extensions only declare functions and filters. The work happens in a lazy runtime (`[FooRuntime::class, 'method']`, tagged `twig.runtime`).
  - Code that reacts to events lives in event subscribers (`src/EventSubscriber/`); Doctrine listeners go in `src/EventListener/Doctrine/`.
- **Forms:** a form type extension names the types it extends in `getExtendedTypes()`, and its `form.type_extension` tag has no `extended_type`: a tag's `extended_type` replaces what `getExtendedTypes()` returns, so the two would disagree without a warning.
- **Messenger:** move slow work to Messenger (`Message/Command/*`, `Message/Handler/*`). Messages carry ids rather than entities, and never secrets or personal data.
- **Workflows:** a `*Workflow` class holds the state and transition constants and a static config that the extension prepends into `framework.workflows`.
- **Validation and serialization** mapping lives in XML under `src/Resources/config/validation/` and `src/Resources/config/serialization/`, not in attributes or form options.
  - Validate with Symfony's own constraints (`File` with `mimeTypes`, `Image` with `maxSize`) in the `sylius` group, and write a custom constraint only for a rule Symfony has none for. Limits live in the constraints, not in plugin configuration: an application tightens them by adding its own constraints.
  - Keep Sylius' or Symfony's default message when it fits: it is already translated, so the plugin adds no keys for it.
- **Routes:**
  - Routes are YAML, named `acme_sylius_example_<section>_<resource>_<action>`.
  - Shop routes are prefixed with `/{_locale}`.
  - Admin routes are prefixed with `/%sylius_admin.path_name%`, which Sylius' admin firewall and access rule match through `sylius.security.admin_regex` ([AdminBundle config.yml v1.14.22](https://github.com/Sylius/Sylius/blob/v1.14.22/src/Sylius/Bundle/AdminBundle/Resources/config/app/config.yml#L42-L43)). Under a literal `/admin`, they fall outside both once an application changes the admin path.
  - Every file under `src/Resources/config/routes/` is imported from both `src/Resources/config/routes.yaml` and `src/Resources/config/routes_no_locale.yaml`.
- **Files:** YAML files use the `.yaml` extension.

## Sylius

- **Resources:**
  - When the plugin adds resources, extend `AbstractResourceBundle`, whose default mapping directory, `src/Resources/config/doctrine/model`, is where the mapping lives. Register the resources from a `resources` node in the configuration tree, using `registerResources()` in the extension. A resource's `classes` node holds `model`, `controller`, `repository` and `factory`, with no `interface` node: the resource bundle maps each interface that only one model implements to that model by itself.
  - A comment about a service the resource bundle generates calls it "registered by the resource bundle" instead of naming the bundle's internal classes.
  - When applications can add their own kinds of something the plugin handles (a new type of video, say), they add one by registering a resource. A compiler pass finds the kinds by scanning `%sylius.resources%` for the plugin's marker interface, instead of reading a list from the plugin's configuration. Each kind names itself through a static method on its model (`getType()`), and a form type extension per kind adds that kind's fields.
  - Name a property after what it holds (`html`, not `code`): Sylius uses `code` for resource codes throughout.
- **Factories:** never `new` a resource. Use the resource factory. When creation needs defaults, decorate `acme_sylius_example.factory.<resource>` with one class per resource: it implements a plugin interface that extends `FactoryInterface` with a narrowed `createNew()`, takes the decorated factory as its first argument and applies the defaults to what that factory creates. The resource's `factory` class stays Sylius' default, so a factory class the application configures still applies.
- **Forms:** resource form types extend `Sylius\Bundle\ResourceBundle\Form\Type\AbstractResourceType`, which takes the data class and the validation groups as constructor arguments. Declare the groups as the parameter `acme_sylius_example.form.type.<resource>.validation_groups` (`['sylius']`, the group the constraints use), as Sylius does with `sylius.form.type.product_image.validation_groups`, and pass it as a `%parameter%` argument. An empty list isn't "no validation": Symfony turns it into `null`, which makes the form inherit its parent's groups.
- **Admin collections:** a collection field in an admin form is a plain `CollectionType` with `allow_add`, `allow_delete`, `by_reference: false` and `block_name: 'entry'`, like the images in Sylius' `ProductTypeExtension` ([v1.14.22](https://github.com/Sylius/Sylius/blob/v1.14.22/src/Sylius/Bundle/CoreBundle/Form/Extension/ProductTypeExtension.php#L56-L64)). Sylius' admin form theme renders it with Add and Delete buttons, and Sylius' admin script `sylius-form-collection.js` adds and removes the rows, so the plugin ships no JavaScript for it.
  - An entry field that depends on the parent gets the parent through `entry_options`, as Sylius passes the product to `ProductImageType`. A new row's form is built before the parent's adder sets the back-reference, so a `PRE_SET_DATA` listener that reads the parent from the entry gets `null`.
- **Grids:**
  - Each admin grid is prepended under `sylius_grid` with the model's class parameter (`%acme_sylius_example.model.<resource>.class%`) as its driver class, so a model class the application configures applies. The plugin is therefore registered before `SyliusGridBundle` (see Configuring other bundles under [Symfony](#symfony)).
  - Applications customise a grid by configuring it under `sylius_grid` in their own config, which merges into the prepended definition. Grids stay arrays rather than PHP grid classes because nothing merges into a grid class: grid mutators, the way to change one, arrive in `sylius/grid-bundle` 1.16 ([UPGRADE.md v1.16.0](https://github.com/Sylius/SyliusGridBundle/blob/v1.16.0/UPGRADE.md#grid-events)), which requires PHP 8.2, above this line's floor.
- **Templates:**
  - Admin and shop templates are injected as blocks on Sylius' template events (`sylius.shop.product.show.content`), prepended under `sylius_ui.events`.
  - Admin menu entries come from a listener on `sylius.menu.admin.main`. Tabs on an admin page come from a listener on that page's menu event, such as `sylius.menu.admin.product.form`.
  - Template directories and file names are snake_case.
  - Admin and shop templates use Semantic UI markup and icons, like Sylius' own admin and shop.
  - Templates rely on the setup the README documents, without `is defined` or null guards for it: a guard turns a missed setup step into a page that silently lacks the feature.
- **JavaScript:** admin and shop JavaScript is plain JavaScript in `src/Resources/public/`, with no build step, so applications never import plugin assets or rebuild theirs.
  - `assets:install`, which Symfony Flex applications run on `composer install`, copies `src/Resources/public/` to `public/bundles/<bundle>/`, where `<bundle>` is the bundle class name in lowercase, without the `Bundle` suffix.
  - Load a script with a `<script>` tag using `asset('bundles/<bundle>/…')`, in a template block on the pages that need it. Use a page's own event (e.g. `sylius.admin.product.update.javascripts`) over `sylius.admin.layout.javascripts` or `sylius.shop.layout.javascripts`, which load on every page.
  - Attach event listeners to `document` rather than to elements, so they also reach the collection rows Sylius' admin script adds after the page loads.
  - The test application installs them with `assets:install --symlink`, so edits to `src/Resources/public/` show without copying again. Browser tests are the exception (see Browser tests under [Add when needed](#add-when-needed)).
- **State machines:** callbacks on Sylius' own state machines (`sylius_order`, `sylius_payment`, …) are prepended under `winzou_state_machine`, the adapter Sylius 1 runs its graphs on by default ([Configuration.php v1.14.22](https://github.com/Sylius/Sylius/blob/v1.14.22/src/Sylius/Abstraction/StateMachine/src/DependencyInjection/Configuration.php#L31)).
- **Extending core entities:** ship an interface plus a trait that carries `#[ORM\…]` attributes, so an attribute-mapped entity needs nothing else, rather than a listener that maps associations onto the application's entity. Sylius-Standard maps the application's entities with attributes ([doctrine.yaml v1.14.6](https://github.com/Sylius/Sylius-Standard/blob/v1.14.6/config/packages/doctrine.yaml#L16-L22)). The README shows how to add both to the application's entity and gives the XML mapping for an application that maps it in XML. The test application uses the trait.

## Doctrine

- Plugin models are mapped in XML (`src/Resources/config/doctrine/model/*.orm.xml`) as `<mapped-superclass>`; the resource bundle turns them into entities. Table names are `acme_sylius_example__<entity>`, where `<entity>` is the model's full short name in snake_case (`LoyaltyProgram` → `acme_sylius_example__loyalty_program`).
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
- **Layout:** tests are split into PHPUnit suites, not groups, because CI's jobs and Infection pick tests by suite. `tests/Unit/` mirrors `src/` and never boots the kernel or touches the database. `tests/Functional/` boots `tests/Application` and runs against MySQL, with fixtures loaded in CI. CI's functional setup starts MySQL, creates the schema and loads the fixtures, but builds no assets: when a functional test renders a page, add `yarn install` and `yarn build` (on Node 20) to the `functional-tests` and `code-coverage` jobs. The test application expects the database and assets rather than tolerating their absence.
- **Data:** a functional or browser test creates the entities it checks through the Sylius factories, and the database-writes bundle (see [Add when needed](#add-when-needed)) rolls them back. It finds anything else it needs in the fixtures (a channel, a product, a customer) by a property, never by id. Third-party data a test reads (a list or a database file) is a small committed fixture, not a download.
- **Conventions:**
  - Mark tests with a `/** @test */` docblock, because PHPUnit 9 reads no attributes, and name them in snake_case BDD style: `it_does_something` or `it_should_do_something_when_condition_is_met`.
  - Use `self::assert…()`. Data providers are `public static`.
  - **Use Prophecy for all test doubles** (`ProphecyTrait` and `$this->prophesize()`), never PHPUnit's `createMock()` or `createStub()`.
  - Prophecy doesn't fill in default arguments: a call `$foo->bar()` doesn't match `$foo->bar(false)->shouldBeCalled()`. Prophesy each call as the code makes it, or use `Argument::cetera()`.
  - Prophecy binds a non-static closure passed to `will()` to the object prophecy, so `$this` inside it is the `ObjectProphecy`, not the test ([CallbackPromise, prophecy v1.27.0](https://github.com/phpspec/prophecy/blob/v1.27.0/src/Prophecy/Promise/CallbackPromise.php#L52-L54)). Make the closure static, and give it what it needs from the test through local variables rather than `$this`.
- **What to use for each kind of class:**
  - DI extension: `Matthias\SymfonyDependencyInjectionTest\PhpUnit\AbstractExtensionTestCase`.
  - Configuration: `Matthias\SymfonyConfigTest\PhpUnit\ConfigurationTestCaseTrait`.
  - Constraint validators: `ConstraintValidatorTestCase`.
- **Console commands:** follow https://symfony.com/doc/6.4/console.html#testing-commands.
  - **Functional tests:** extend `KernelTestCase` and create `new Application(self::$kernel)`, using the FrameworkBundle `Application`. Get the command with `$application->find('<command name>')` and run it with `CommandTester::execute()`.
  - **Unit tests:** construct the command with Prophecy doubles and pass it to `new CommandTester($command)`.
  - **Arguments and options:**
    - Pass options with two dashes, e.g. `'--dry-run' => true`. `InputOption::VALUE_NONE` options take `true`, and array options take an array.
    - Answer interactive questions with `$commandTester->setInputs([...])`.
  - **Assertions:**
    - Use `$commandTester->assertCommandIsSuccessful()` and assert on `getDisplay()`.
    - Pass `['capture_stderr_separately' => true]` to `execute()` when testing stderr or `section()` output.
  - **Console events:** `CommandTester` doesn't dispatch them. To test events, or the application as a whole, use `ApplicationTester`, and call `$application->setAutoExit(false)` first.
- **Form types:** follow https://symfony.com/doc/6.4/form/unit_testing.html. Test the plugin's own form types; built-in and third-party types need no tests.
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

- Cover every UI change (templates, template events, forms, grids, flash messages, styling) with a browser test in `tests/Browser/` (see Browser tests under [Add when needed](#add-when-needed)). Test both what renders and how it behaves, e.g. submit the form.
- Before reporting the work as done, take a screenshot of each page the change touches with `$page->screenshot()` and look at it.
- The unit and functional suites, PHPStan and ECS don't catch broken template events, missing JavaScript or layout regressions. A block on a misspelled event fails silently, so only the rendered page shows that it works.

Writing browser tests that pass on every run:

- **Waiting:** the test's PHP process serves the page's requests only while it is inside a Playwright call. Wait through Playwright: `waitForLoadState()`, `waitForResponse()`, `waitForFunction()` and `expect()` from `Playwright\Testing`. A `usleep()` stalls the page, because nothing answers its requests while PHP sleeps.
  - After `visit()`, call `$page->waitForLoadState('networkidle')` before the first fill or click, so Sylius' scripts have bound their handlers.
  - After a submit, wait for its result, such as the flash message, before checking the page.
- **Redirects:** the browser never receives a redirect. playwright-symfony answers the redirecting request with an empty 204 and then navigates to the target, and on a busy CI runner that navigation can cancel the 204 before Chromium reports it ([playwright-server.js](https://github.com/playwright-php/playwright/blob/v1.6.0/bin/playwright-server.js#L148-L153) and [core.js](https://github.com/playwright-php/playwright/blob/v1.6.0/bin/lib/core.js#L221-L249), playwright-php/playwright v1.6.0). Assert a redirect by its request event, and wait for responses only from the final URL.
- **Uploads:** a native `multipart/form-data` submit reaches the kernel with an empty file, because playwright-symfony answers requests through Chromium's request interception ([playwright-php/playwright-symfony#70](https://github.com/playwright-php/playwright-symfony/issues/70)). A form the browser suite uploads through sends its file with `fetch()` and `FormData`, and still works as a plain form post without JavaScript.
- **Data:** clear the entity manager after creating the data and before the page reads it. The page then loads translatable entities through Doctrine, which sets the locale their translations are read in; one still in the identity map has none, and the page fails with "No locale has been set". To check out as a logged-in customer, give the cart its customer with `setCustomerWithAuthorization()`, because the cart context ignores a customer's cart that a guest created.
- **Hooks:** elements a test needs get a hook through `{{ sylius_test_html_attribute('name', value) }}`, never a raw `data-test-*` attribute.
- **Checkboxes:** Sylius' scripts run Semantic UI's `$('.ui.checkbox').checkbox()` ([app.js v1.14.22](https://github.com/Sylius/Sylius/blob/v1.14.22/src/Sylius/Bundle/UiBundle/Resources/private/js/app.js#L34)), which gives each checkbox and radio input the class `hidden`, styled `opacity: 0` and `z-index: -1`, so the `<label>` beside it takes the click ([checkbox.js](https://github.com/Semantic-Org/Semantic-UI-CSS/blob/2.5.0/components/checkbox.js#L65-L72) and [checkbox.css](https://github.com/Semantic-Org/Semantic-UI-CSS/blob/2.5.0/components/checkbox.css#L242-L244), semantic-ui-css 2.5.0). Click the label rather than `check()` the input. A choice field stays a native `<select>`, which `selectOption()` drives; only autocomplete fields become Semantic UI dropdowns.
- **Assets:** a file outside the bridge's prefixes is a 404 that fails no test on its own, so assert that an image has loaded (`naturalWidth > 0`) before measuring it.
- **Screenshots:** pass `$page->screenshot()` an absolute path, because the Playwright server resolves a relative one against its own working directory. Don't name a test method `screenshot()`, which `PlaywrightTestCase` already has.

## Quality Gates

- **PHPStan** runs at level max with the Symfony, Doctrine, PHPUnit and Prophecy extensions, without a baseline. Fix errors rather than ignore them.
  - A docblock that would only say `mixed` stays out (see [Code Style](#code-style--design)). When PHPStan then reports `missingType.generics`, `missingType.iterableValue` or `missingType.parameter`, or reports `trait.unused` for a trait meant for the application's entities, ignore that identifier for the whole project in `phpstan.neon` rather than writing the docblock or an inline ignore.
  - Ignore `doctrine.associationType` and `doctrine.columnType` for the whole project too. phpstan-doctrine checks an association typed to an interface against the class `resolve_target_entities` maps it to, and reports the interface type as a mismatch, though Sylius' own models map the same way.
  - Any other unavoidable ignore is scoped to the error identifier and the line, with a comment saying why.
  - Narrow what a container or service locator's `get()` returns with a stub file (`stubFiles` in `phpstan.neon`), not a local `@var`.
  - `phpstan.neon` boots the test application through `symfony.consoleApplicationLoader` and `doctrine.objectManagerLoader` (`tests/PHPStan/`). The object manager loader lets phpstan-doctrine read the XML mapping and resolve repository generics such as `@extends RepositoryInterface<T>`; the console loader types a command's options and arguments.
  - Once the plugin has a console command, `require-dev` holds `symfony/translation: ^6.4.3` and `nikic/php-parser: ^5.0`. PHPStan boots the console loader when it analyses a command, and `symfony/translation` up to 6.4.2 then builds its `PhpAstExtractor` with php-parser 4's `ParserFactory::create()`, which PHPStan's own php-parser 5 lacks. Sylius allows translation 6.4.0, so the lowest dependencies crash PHPStan without the floor ([symfony/symfony#53453](https://github.com/symfony/symfony/pull/53453)).
- **Rector** `--dry-run` must be clean; CI fails otherwise.
- **ECS** checks the test application's own PHP files (`Kernel.php`, `config/bootstrap.php`), which PHPStan and Rector skip, so `ecs.php` skips only what is generated or installed there.
- **Infection** runs only the `unit` suite (`testFrameworkOptions` in `infection.json.dist`), because the mutation-tests job has no database. `minMsi` and `minCoveredMsi` in `infection.json.dist` only go up: when tests raise the score, raise them in the same change, and never lower them to get a change through.
  - Every mutant counts, equivalent ones included: kill it, or let it count against the score. `infection.json.dist` ignores no mutator and no source code.
  - Infection runs without `--with-uncovered`, so it mutates only code the unit suite covers. Code that only functional tests reach (a repository, a Doctrine listener) gets no mutants, so neither score drops.
  - That code escapes mutation testing, so put logic worth mutating in services the unit suite covers.
  - Infection runs only the tests that coverage credits with a line. A test whose call into a file only ever ends in an exception thrown out of it gets no line there, so a mutant it would kill can show as escaped. Apply such a mutant by hand and run the test before writing more tests for it.
  - On PHP 8.4, run it with `--initial-tests-php-options="-d log_errors=0"`. Every `api-platform/core` 2.7 release raises implicit-nullable deprecations on PHP 8.4, the PHP CLI writes them to stderr when `log_errors` is on and no `error_log` is set, and Infection stops its initial test run at the first stderr output ([InitialTestsRunner, infection 0.29.14](https://github.com/infection/infection/blob/0.29.14/src/Process/Runner/InitialTestsRunner.php#L71-L75)). CI's mutation-tests job runs PHP 8.3.
- **composer-dependency-analyser** runs in CI with `require-dev` removed, so it sees the split `sylius/*` packages. Every package used in `src/` must be in `require`, and every ignore needs a comment explaining why.
  - That includes each split Sylius package whose classes the code uses (`instanceof`, a type, `new`, a static call; a docblock-only use doesn't count).
  - It checks PHP extensions too: a class, function or constant from an extension (`ZipArchive`, `filter_var()`) needs its `ext-*` in `require` (`ext-zip`, `ext-filter`).
  - A `require` package the code uses only through configuration, never as a PHP symbol, is reported unused: remove it from `require` rather than ignoring it.
  - Act on CI's result. Locally, the `sylius/sylius` that `setono/sylius-plugin-pack` brings replaces the split packages, so the analyser reports them as shadow or unused dependencies, and ignores for that would never apply in CI. To reproduce CI, run it in a scratch clone after `composer config --unset require-dev` and `composer update`.
  - Only those `sylius/*` findings are local noise. Read the whole local output, never just its tail: a real finding prints among them, such as an `ext-filter` shadow dependency from `filter_var()`.
- **Dependencies:**
  - `require` lists each split Sylius package the code uses, never `sylius/sylius`. `require-dev` gets Sylius and the quality tools from `setono/sylius-plugin-pack` (`~1.14.1`), which pins `sylius/sylius` for the test application.
  - Symfony components are constrained to `^6.4`, the only Symfony version CI tests (`~6.4.0`). The `symfony/*-contracts` packages keep their own version ranges.
  - `config.audit.block-insecure` is `false`. Every `api-platform/core` 2.7 release, which Sylius 1.14 requires, falls under advisories fixed only in 4.x ([GHSA-pjhx-3c3w-9v23](https://github.com/advisories/GHSA-pjhx-3c3w-9v23), [GHSA-9rjg-x2p2-h68h](https://github.com/advisories/GHSA-9rjg-x2p2-h68h)). The split `sylius/core` 1.14 that the dependency-analysis job installs requires `league/flysystem: ^2.4` ([composer.json v1.14.22](https://github.com/Sylius/Sylius/blob/v1.14.22/src/Sylius/Component/Core/composer.json#L32)), and every Flysystem 2 release falls under [GHSA-cxf4-7mrp-vvpr](https://github.com/advisories/GHSA-cxf4-7mrp-vvpr). Composer 2.9 and later leave insecure versions out of resolution by default ([composer/composer#11956](https://github.com/composer/composer/pull/11956)), so neither would install.
- **Dev-only version pins:**
  - They go in `require-dev`, never in `conflict`, so they don't affect projects installing the plugin.
  - Prefer a floor on the fixed package (e.g. `gedmo/doctrine-extensions: ^3.22.2`) over holding back other packages.
  - The commit explains why the pin exists and when it can go.
- **Lowest dependencies:** before pushing dependency changes, sanity-check them with `composer update --prefer-lowest && composer analyse && composer phpunit`. That resolves more freely than CI. Each CI lane on the lowest dependencies holds Symfony to one minor through Symfony Flex's `SYMFONY_REQUIRE`, with Flex installed globally, and the plugin doesn't require Flex itself. To reproduce a lane, copy `composer.json` alone into a scratch directory and run `SYMFONY_REQUIRE='~6.4.0' composer update --prefer-lowest --prefer-stable` there, with a throwaway `COMPOSER_HOME` that has `symfony/flex` installed and allowed globally. The scratch copy leaves the checkout's `vendor/` as it is.
- **Composer:** run `composer normalize` after `composer require`. `composer validate --strict` must pass.

## Translations

Plugins built from this skeleton should be translated into the following locales (source locale is English):

- Nordic: Danish (`da`), Swedish (`sv`), Norwegian (`no`), Finnish (`fi`)
- Large EU: German (`de`), French (`fr`), Spanish (`es`), Italian (`it`), Dutch (`nl`), Polish (`pl`)
- Other common Sylius locales: Portuguese (`pt`), Czech (`cs`), Hungarian (`hu`), Romanian (`ro`), Ukrainian (`uk`)

Translation files live in `src/Resources/translations/` and follow Symfony's `<domain>.<locale>.yaml` naming, in the `messages`, `flashes` and `validators` domains. Keys are namespaced by the extension alias (`acme_sylius_example.ui.*`, `acme_sylius_example.form.*`).

Whenever you add, rename or remove a key, do it in every locale file in the same change, not just `en`. Keep brand names and `{{ placeholders }}` untranslated, and use `no` (not `nb`) for Norwegian: Symfony's translator falls back from both `nb` and `nn` to `no` ([parents.json, symfony/translation v6.4.0](https://github.com/symfony/translation/blob/v6.4.0/Resources/data/parents.json#L123-L124)).

## CI

The `build` workflow (`.github/workflows/build.yaml`) runs on pull requests and on pushes to `1.*.x`, `master` and `main`, and skips changes that only touch Markdown. Most jobs run a matrix of PHP 8.1/8.2/8.3 × Symfony ~6.4 × lowest/highest dependencies. The jobs are:

- **Coding standards:** composer validate/normalize, ECS, Rector, `lint:yaml`, `lint:twig` and `symfony lsp:check` (because `.symfony-lsp.json` exists), on PHP 8.1, the floor, so syntax newer than the floor fails. `lsp:check` fails on a literal translation key that's in no catalogue of its domain (a `TranslatableMessage` with no domain is in `messages`) and on a message whose parameters don't match its translation's placeholders, tests included. `.symfony-lsp.json` sets `releaseMetadata: false`: otherwise Symfony Language Tools checks the project's Symfony branch against `supported_versions` in `symfony.com/releases.json`, which dropped 6.4 when its bug-fix support ended, and refuses to analyse the project.
- **Dependency analysis:** with `require-dev` removed.
- **Static code analysis:** PHPStan.
- **Unit tests:** the `unit` suite.
- **Functional tests:** runs `lint:container`, creates the schema, runs `doctrine:schema:validate`, loads the fixtures and runs the `functional` suite.
- **Mutation tests:** Infection on the `unit` suite, without a database.
- **Code coverage:** sets up the test application's database like the functional tests do, runs every suite with pcov and uploads the coverage to Codecov.

The Roave backwards compatibility check is a separate workflow (`backwards-compatibility-check.yaml`) that runs on pull requests. It runs the checker on PHP 8.4: every checker release that PHP 8.1 to 8.3 can install needs an `azjezz/psl` version that Composer blocks for a security advisory ([GHSA-q8cp-xq93-r9jr](https://github.com/php-standard-library/php-standard-library/security/advisories/GHSA-q8cp-xq93-r9jr)), and the checker ignores the plugin's platform requirements when it installs each side.

The setup every job needs lives in `build.yaml` itself. A job that needs MySQL runs it as a `mysql:8.0` service container, because runner images don't reliably ship MySQL (`ubuntu-latest` is Ubuntu 26.04, which has none). Its health check pings over TCP (`--host=127.0.0.1`), because the image's entrypoint first runs a temporary server on the socket only while it initialises, and a socket ping would pass before the real server listens ([8.0/docker-entrypoint.sh, docker-library/mysql](https://github.com/docker-library/mysql/blob/6b2fc013b75c/8.0/docker-entrypoint.sh#L122-L124)). Leave `runs-on` at `ubuntu-latest`, and when touching a workflow, use the newest major of each action.
