## Coding standards

### Linting your changes

Rubocop helps us maintain consistent code quality by enforcing style guidelines
and catching potential bugs by ensuring:

- Consistent formatting makes code easier to read and maintain
- Early detection of code smells and potential bugs
- Encourages developers to follow current best practices for Rails applications

Rubocop might fail due to style violations, syntax errors, or when new rules
conflict with existing code.

To run rubocop on your changes, use the following make target in your terminal:

```sh
make lint
```

Rubocop should always return no errors or warnings. Don't worry though, the
errors are usually straightforward to fix.

### Running the tests

Testing Rails applications locally helps catch issues before they reach
production. Our test suite can include unit tests (models, helpers, and
controllers), as well as integration tests.

Run the full test suite with the following make target in your terminal:

```sh
make test
```

For faster feedback during development:

- Run a specific test file: `bundle exec rspec path/to/spec_file.rb`
- Run a specific test: `bundle exec rspec path/to/spec_file.rb:42` (line number)

If tests are failing, check for application setup issues, missing test
dependencies, or stale test data.

## Deployment

The detailed deployment mapping is described in `deployment.yml`. At the time of
writing, using the new infrastructure, the deployment process is as follows:

- commits to the `dev` branch will deploy the [dev](https://hmlr-dev-pres.epimorphics.net/app/ppd/) server
- commits to the `preprod` branch will deploy the [pre-production](https://hmlr-preprod-pres.epimorphics.net/app/ppd/) server
  - Pre-production is secured by authentication, please request access if needed
- any commit on the `prod` branch will deploy the [production](https://landregistry.data.gov.uk/app/ppd/) server as a new
  release

If the commit is a "new" release, the deployment should be tagged with the same
semantic version number matching the  `BREAKING.FEATURE.PATCH` format, e.g.
`v1.2.3`, the same as should be set in the `/app/lib/version.rb`; also, a short
annotation summarising the updates should be included in the tag as well.

Once the production deployment has been completed and verified, please create a
release on the repository using the same semantic version number. Utilise the
`Generate release notes from commit log` option to create specific notes on the
contained changes as well as the ability to diff agains the previous version.

### `entrypoint.sh` features

- Workaround to removing the PID lock of the Rails process in the event of the
  application crashing and not releasing the process.
- Guards to ensure the required environment variables are set accordingly and
  trigger the build to fail noisily and log to the system.
- Rails secret creation for `SECRET_KEY_BASE` assignment; see
  [Runtime Configuration environment variables](https://github.com/epimorphics/ppd-explorer/wiki#runtime-configuration-environment-variables).

## Issues

Please add issues to the [shared issues
list](https://github.com/epimorphics/hmlr-linked-data/issues)
