A default phar file is provided in the [releases](https://github.com/Smile-SA/gdpr-dump/releases) section of the project on GitHub.

However, it is also possible to compile the phar manually.
This allows to customize the phar file, e.g. adding faker locales, custom converters or custom templates.


## How to Compile the Phar

First, set up the project:

1. Fork the project, then clone it.
2. Do whatever you need (add custom converters, custom templates, change the default locale...).

Then, you can run the compiler with the following command:

```
make compile c="--locale=en_US"
```

If you omit the `--locale` option, the phar file will contain all locales supported by Faker.
This drastically increases the size of the phar file.

## Adding Custom Converters

To add converters, there are only two requirements:

- The file must be in the directory "src/Converter" (or a subdirectory).
- The class must implement the interface `ConverterInterface`.

## Adding Custom Templates

Templates are located in the directory "app/config/templates".
The files must use the `.yaml` extension.

## Faker Locales

The official phar file is only bundled with the "en_US" locale (to reduce the phar file size).

### Changing the Default Locale

The locale used by default is defined by the parameter `faker.locale` in app/config/services.yaml.
For example, to change the default locale to "fr_FR":

```yaml
parameters:
    # ...
    faker.locale: 'fr_FR'
```

Then, compile with the following command:

```
make compile c="--locale=fr_FR"
```

### Adding Multiple Locales

To add multiple locales to the phar file, you must compile it with the `--locale` option.
For example, to compile a phar file that includes "en_US", "de_DE" and "fr_FR":

```
make compile c="--locale=en_US --locale=fr_FR --locale=de_DE"
```

Available locales can be found in the official [faker documentation](https://fakerphp.github.io/).