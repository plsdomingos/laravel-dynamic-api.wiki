# Scope

The purpose of this document is to guide you through building and configuring models to ensure seamless integration with Laravel Dynamic API.

To learn more about models, please also read [laravel documentation](https://laravel.com/docs/11.x/eloquent).

# Create a new model

All models must extend the 'Model' class from the 'EduwoBackendEngine\Models' namespace. As you may know, one of the goals of the Eduwo Backend Engine is to run CRUD endpoints related to models and relationships by only creating models and adding all necessary configurations inside them. However, in order for this to work, certain rules must be followed.

The models can be created using the make:model PHP command. For example, to create the 'school' model, we can run the command php artisan make:model school.

The model's default namespace is `App\Models`, but the value can be configured in the configuration file `backend-engine.php` using the string field `models_namespace`, for example `'models_namespace' => '\EduwoModel\Models\\'`.

All classes that use a different namespace must be also added in the configuration file `backend-engine.php` inside the array field `dynamic_route_modules` with the name and the class name, for example:

```php
    'dynamic_route_modules' => [
        'school' => \MyApp\Models\School::class
    ],
```

The engine is ready to receive translations using the library [astrotomic/laravel-translatable](https://github.com/Astrotomic/laravel-translatable). The translations tables must have the singular name of "main table" with the sufix `_translations`. Using the school's example. The main table must be `schools`, the translation table must be`school_translations`, the models must be `School.php` and `SchoolTranslation.php`.

In general, there are four types of fields:

- **Main Fields**: These are the fields that include the columns in both the main table and the translation table.
- **Translated Fields**: These are the fields that are located only in the translation table.
- **Appends**: These are additional fields that are added to the output.
- **With Fields**: These are the fields that represent model relationships."

## Main Fields

In laravel the main fields must be inside the variable `$fillable`. In this case, the fields must be inside the constant `FIELDS` and the variable `$fillable` will be equal to that constant.

Example in model school:

```php
    protected $fillable = School::FIELDS;
    const FIELDS = [
        'id',
        'created_at',
        'updated_at',
        'premium',
        'public_email',
        'name',
        'short_name',
        'description',
    ];
```

## Translated fields

In laravel with the extension `"astrotomic/laravel-translatable"` requires a variable called `$translatedAttributes` in the model with all translated fields inside. In this case, the fields must be inside the constant `TRANSLATED_FIELDS` and the variable `$translatedAttributes` will be equal to that constant.

Example in model school:

```php
    protected $translatedAttributes = School::TRANSLATED_FIELDS;
    const TRANSLATED_FIELDS = [
        'name',
        'short_name',
        'description',
    ];
```

Tipp: Since PHP 8.2 it's possible to add an array constant inside another array constant in compilation time. So the previous code can be simplified like this:


```php
    protected $fillable = School::FIELDS;
    const FIELDS = [
        ...School::TRANSLATED_FIELDS,
        'id',
        'created_at',
        'updated_at',
        'premium',
        'public_email',
    ];

    protected $translatedAttributes = School::TRANSLATED_FIELDS;
    const TRANSLATED_FIELDS = [
        'name',
        'short_name',
        'description',
    ];
```

## Appends

In laravel the appends must be inside the variable `$appends`. In this case, the appends must be inside the constant `APPEND_FIELDS` and the variable `$appends` will be equal to that constant.

Example in model school:

```php
    protected $appends = School::APPEND_FIELDS;
    const APPEND_FIELDS = [
        'public_url',
    ];
```

All appends must have the correspondent function. Check [laravel documentation](https://laravel.com/docs/10.x/eloquent-serialization).

## With fields

The relationships must be inside the constant `WITH_FIELDS`. In this case we will not assign the values of this constant to a variable, because the relations must be returned only if it's necessary.

Example in model school:

```php
    const WITH_FIELDS = [
        'courses',
        'awards',
    ];
```

All relationships must have the correspondent function. Check [laravel documentation](https://laravel.com/docs/10.x/eloquent-relationships).