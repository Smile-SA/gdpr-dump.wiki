A default phar file is provided in the [releases](https://github.com/Smile-SA/gdpr-dump/releases) section of the project on GitHub.

However, it is also possible to compile the phar manually.

## How to Compile the Phar

First, set up the project:

1. Fork the project, then clone it.
2. Do whatever you need (add custom converters, custom templates, change the default faker locale...).

To compile a phar file that includes all faker locales (~13 MB):

```
make compile
```

Or to reduce the phar file size, you can compile it with a defined list of faker locales:

```
make compile c="--locale=en_US"
```

Note: the `en_US` locale is always included, even when omitted, because it is used as a fallback locale by Faker.

## Adding Custom Converters

To add converters, there are only two requirements:

- The file must be in the directory "src/Converter" (or a subdirectory).
- The class must implement the interface `ConverterInterface`.

## Adding Custom Templates

Templates are located in the directory "app/config/templates".
The files must use the `.yaml` extension.

## Changing the Default Faker Locale

The locale used by default is defined by the parameter `faker.locale` in app/config/services.yaml.

For example, to change the default locale to "fr_FR":

```yaml
parameters:
    # ...
    faker.locale: 'fr_FR'
```
