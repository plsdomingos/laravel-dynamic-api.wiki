# Scope

The purpose of this document is to guide you through building and configuring models to ensure seamless integration with Laravel Dynamic API.

To learn more about models, please also read [laravel documentation](https://laravel.com/docs/11.x/eloquent).

# Create a new model

All models must extend the [`Model`](https://github.com/plsdomingos/laravel-dynamic-api/blob/main/src/Models/Model.php) class from the `LaravelDynamicApi\Models` namespace. 

As you may know, one of the key goals of Laravel Dynamic API is to automatically handle RESTful APIs for models and their relationships—without the need for routes or controllers—by simply defining and configuring the models themselves.

However, for this to work seamlessly, certain rules must be followed.

The models can be created manually using the [`make:model`](https://laravel.com/docs/11.x/eloquent#generating-model-classes) command.

By default, models are placed in the `App\Models` namespace. However, this can be customized in the  `laravel-dynamic-api.php` configuration file by setting the `models_namespace` key. For example 

```php
models_namespace' => '\MyProject\Models\\'
```

If a model uses a namespace different from the default, it must be added to the `laravel-dynamic-api.php` configuration file using the key `dynamic_route_modules` with the name and the class name. This ensures the Laravel Dynamic API recognizes it properly. For example:

```php
    'dynamic_route_modules' => [
        'my_model' => \MyApp\Models\MyModel::class
    ],
```

Laravel Dynamic API atively supports translations using the [astrotomic/laravel-translatable](https://github.com/Astrotomic/laravel-translatable) library. 

Translation tables must follow a specific naming pattern: they should use the singular form of the main table's name with the `_translations` suffix. For example:

If the main table is my_models, the translation table must be my_model_translations.
The corresponding models should be MyModel.php and MyModelTranslation.php.

Read more in the official [documentation](https://docs.astrotomic.info/laravel-translatable).

In general, there are four types of fields:

- **Main Fields**: All columns joined from the main table and translations
- **Translated Fields**: Columns that exist only in the translation table.
- **Appends**: Additional fields dynamically added to the output.
- **With Fields**: Fields representing model relationships.

## Main Fields

In Laravel, main fields must be defined inside the `$fillable` variable. However, in this case, they should be placed inside the `FIELDS` constant, and `$fillable` should reference that constant.

Example:

```php
    protected $fillable = self::FIELDS;
    const FIELDS = ['id', 'premium', 'title', 'description'];
;
```

## Translated fields

When using the [astrotomic/laravel-translatable](https://github.com/Astrotomic/laravel-translatable package, the model must include a `$translatedAttributes` variable containing all translated fields.

In this case, the fields should be placed inside the `TRANSLATED_FIELDS` constant, and `$translatedAttributes` should reference that constant.

Example:

```php
    protected $translatedAttributes = self::TRANSLATED_FIELDS;
    const TRANSLATED_FIELDS = ['title', 'description'];
```

Tipp: Since PHP 8.2 it's possible to add an array constant inside another array constant in compilation time. So the previous code can be simplified like this:


```php
    protected $fillable = self::FIELDS;
    const FIELDS = [
        ...self::TRANSLATED_FIELDS,
        'id', 'premium'
    ];

    protected $translatedAttributes = self::TRANSLATED_FIELDS;
    const TRANSLATED_FIELDS = ['title', 'description'];
```

## Appends

In Laravel, appended fields must be defined inside the `$appends` variable. However, in this case, they should be placed inside the `APPEND_FIELDS` constant, and `$appends` should reference that constant.

Example in model school:

```php
    protected $appends = self::APPEND_FIELDS;
    const APPEND_FIELDS = ['my_append'];
```

All appends must have the correspondent function. Check [laravel documentation](https://laravel.com/docs/11.x/eloquent-serialization#appending-values-to-json).

## With fields

Model relationships should be defined inside the `WITH_FIELDS` constant. However, unlike other field types, the values of this constant should not be assigned to a variable. Relationships will be returned only when needed, allowing for more efficient queries.

Example in model school:

```php
    const WITH_FIELDS = ['my_belongs_to','my_has_many'];
```

All relationships must have a correspondent function. Check [laravel documentation](https://laravel.com/docs/11.x/eloquent-relationships#main-content).