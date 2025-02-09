# Scope

All [actions](https://laravel.com/docs/11.x/controllers#basic-controllers) handled by Laravel are supported, except for the `create` action, since Laravel Dynamic API does not handle the view part of Laravel.

From the model, you can configure whether to allow, allow with restrictions, or block specific actions.

All possible configurations will be explained in detail below.

# Execution types

The execution type is defined dynamically using the name of the route. The file [`dynamic_routes.php`](https://github.com/plsdomingos/laravel-dynamic-api/blob/main/src/Routes/dynamic_routes.php).

RESTFul APIs:

| Method | Route | NAme|
| - | - | - |
| GET | /`modelClass` | `index`
| GET | /`modelClass`/`model` | `show`
| GET | /`modelClass`/`export` | `export`
| PUT | /`modelClass`/`model` | `update`
| POST | /`modelClass` | `store`
| PUT | /`modelClass` | `bulkUpdate`
| DELETE | /`modelClass` | `bulkDestroy`
| DELETE | /`modelClass`/`model` | `destroy`
| POST | /`modelClass`/`exec`/`function` | `function`
| POST | /`modelClass`/`model`/`exec`/`function` | `functionModel`

RESTFull APIs for relations:

| Method | Route | Name |
| - | - | - |
| GET | /`modelClass`/`model`/`relation` | `relationIndex`
| GET | /`modelClass`/`model`/`relation`/`relationModel` | `relationShow`
| PUT | /`modelClass`/`model`/`relation`/`relationModel` | `relationUpdate`
| POST | /`modelClass`/`model`/`relation` | `relationStore`
| PUT | /`modelClass`/`model`/`relation` | `relationBulkUpdate`
| DELETE | /`modelClass`/`model`/`relation` | `relationBulkDestroy`
| DELETE | /`modelClass`/`model`/`relation`/`relationModel` | `relationDestroy`
| POST | /`modelClass`/`relation`/`exec`/`function` | `relationFunction`
| POST | /`modelClass`/`relation`/`relationModel`/`exec`/`function` | `relationFunctionModel`

# Execution validations

The [`validateExecution`](https://github.com/plsdomingos/laravel-dynamic-api/blob/main/src/Traits/EngineValidationFunctions.php) function is called within the constructor of the [ControllerExecution](https://github.com/plsdomingos/laravel-dynamic-api/blob/main/src/Controllers/ControllerExecution.php). This function performs 4 key validations:

1. **Execution Type Allowed** – Checks if the execution type is allowed. By default, `GET` methods are allowed.
2. **Authentication Requirement** – Checks if authentication is required to execute the action. By default, `GET` methods don't need authentication.
3. **User Profile Permissions** – Ensures the user’s profile is permitted to execute the action. This is checked only if authentication is required. The `super_admin` profile is always allowed.By default, `GET` methods are allowed for all profiles.
4. **Custom Validations** – Validations defined by the user and configured within the model.

Execute validations can be configured generically or specifically by type per model. Below it's possible to see how to configure these validations

## 1. Execution type allowed

Execution types can be configured in two ways:

* **Generic Configuration** – Defined in the `laravel-dynamic-api.php` configuration file, applying to all models.
* **Local (Per-Model) Configuration** – Defined inside individual models, overriding the generic settings.

By default, all `GET` endpoints are allowed without any restriction. `PUT`, `POST`, and `DELETE` can be executed if the user is authenticated and the profile is `super_admin`.

In both ways to configure the execution type the name of the action must be the key of the array

### Generic configuration

The generic way to allow execution types is using the `laravel-dynamic-api.php` configuration file and the variable `execution_types`.

Example: 

```php
    'execution_types' => [
        // RESTFul
        'index' => [ /** OPTIONS */ ],
        'show' => [ /** OPTIONS */ ],
        'export' => [ /** OPTIONS */ ],
        'store' => [ /** OPTIONS */ ],
        'update' => [ /** OPTIONS */ ],
        'destroy' => [ /** OPTIONS */ ],
        'function' => [ /** OPTIONS */ ],
        'functionModel' => [ /** OPTIONS */ ],
        // Bulk
        'bulkUpdate' => [ /** OPTIONS */ ],
        'bulkDestroy' => [ /** OPTIONS */ ],
        // Relation
        'relationIndex' => [ /** OPTIONS */ ],
        'relationShow' => [ /** OPTIONS */ ],
        'relationStore' => [ /** OPTIONS */ ],
        'relationUpdate' => [ /** OPTIONS */ ],
        'relationDestroy' => [ /** OPTIONS */ ],
        'relationFunction' => [ /** OPTIONS */ ],
        'relationFunctionModel' => [ /** OPTIONS */ ],
        // Relation Bulk
        'relationBulkUpdate' => [ /** OPTIONS */ ],
        'relationBulkDestroy' => [ /** OPTIONS */ ],
    ],
```

### Local (Per-Model) Configuration

Using the same logic but inside the model class adding the action to the respective constant.

* It's possible to allow (or change the options) adding the action on the key of the constant array `EXECUTION_TYPES`
* It's also possible to block execution types for a specific model using the constants array `BLOCK_EXECUTION_TYPE`

NOTE: If the action is not configured inside the model, it uses the generic configuration.

```php
    const EXECUTION_TYPES = [
        'store' => [ /** OPTIONS */ ],
    ];
```

```php
    const BLOCK_EXECUTION_TYPE = [
        'show',
    ];
```

## 2. Authentication requirement

By default, all `GET` endpoints don't need authentication. To execute a `PUT`, `POST`, and `DELETE` authentication is required.

Authentication can be configured globally or locally in the model. The option is `'authentication'`, and it should be either `true` or `false`. If `true`, authentication is required; if `false`, it is not.

If the option `'authentication'` is not included, the default value is used.

Example:

```php
    'execution_types' => [
        'show' => [ 'authentication' => true ],
        'store' => [ 'authentication' => false ],
    ];
```

```php
    const EXECUTION_TYPES = [
        'show' => [ 'authentication' => true ],
        'store' => [ 'authentication' => false ],
    ];
```

## 3. User Profile Permissions

By default, a `super_admin` profile can perform any actions and cannot be blocked. The `GET` actions are allowed by default for all profiles, while `PUT`, `POST`, and `DELETE` actions are blocked by default.

The option `'profiles'` should be an arraycontaining the allowed profiles for each action. This is validated only for actions that require authentication.

If the option `'profiles'` is not included, the default value is used.

`laravel-dynamic-api.php`
```php
    'execution_types' => [
        'update' => [ 'authentication' => true, 'profiles' => ['update_admin'] ],
    ];
```

Locally in the model:
```php
    const EXECUTION_TYPES = [
        'store' => [ 'authentication' => true, 'profiles' => ['create_admin'] ],
    ];
```

## 4. Custom Validations

Inside the model, you can override the [`isAllowed`](https://github.com/plsdomingos/laravel-dynamic-api/blob/main/src/Models/Model.php) function to create custom validations for each model. By default, this function returns `true`, allowing execution; if it returns `false`, the action will not be executed.

Function:
```
    public static function isAllowed(
        string $type,
        Request $request,
        string $modelClass,
        string $modelName,
        object | null $model,
        string | null $relationClass,
        string | null $relationName,
        object | null $relationModel,
        string $locale,
        object | null $authUser,
    ): bool {
        // To be overwritten in the model.
        return true;
    }
```

# Request validation

Before executing any function, the request is validated. By default, `PUT`, and `POST` actions have mandatory validation rules.

You can define whether rules are mandatory or not per execution type using the `'mandatory_rules'` option. If `true`, rules are required; if `false`, it is not.

`laravel-dynamic-api.php`
```php
    'execution_types' => [
        'update' => [ 'authentication' => true, 'profiles' => ['update_admin'], 'mandatory_rules' => false ],
    ];
```

Locally in the model:
```php
    const EXECUTION_TYPES = [
        'store' => [ 'authentication' => true, 'profiles' => ['store_admin'], 'mandatory_rules' => true ],
    ];
```

The validation rules are defined using the `VALIDATION_RULES` constant, which must be defined per model. Global validation rules are not supported.

Validation rules in Laravel Dynamic API are categorized into three groups:

1. **Laravel Rules** – Laravel provides a wide range of [built-in validation rules](https://laravel.com/docs/11.x/validation). All of them can be defined within our validation rules.
2. **Specific Rules** – Custom rules can be applied to individual fields based on specific conditions.
3. **Profiles** – By default, the `super_admin` role can store or update all fields. To grant access to other profiles, each field must be explicitly configured.

## 1. Laravel rules

To learn and understand validation rules, please read Laravel documentation about [validations](https://laravel.com/docs/11.x/validation). If you use only Laravel validations you can add directly to the field without any extra parameters.

```php
const VALIDATION_RULES = [
    'store' => [
        'name' => ['laravel_rules' => ['required|string']],
    ]
];
```

Or:

```php
const VALIDATION_RULES = [
    'store' => [
        'name' => 'required|string',
    ]
];
```

## 2. Specific rules

Specific rules can be defined globally or locally within a model. Currently, only one global rule is provided: `unique_locale`, which ensures that a field’s value is unique across different locales.

To define custom specific rules, override the [`generateSpecificRules`](https://github.com/plsdomingos/laravel-dynamic-api/blob/main/src/Models/Model.php), function in the model. For example, to prevent URLs in a field (except for `super_admin` users), use the following logic:

Locally in the model:
```php
    const VALIDATION_RULES = [
        'store' =>
        [
            'description' => ['laravel_rules' => ['required|string'], 'specific_rules' => ['disallow_urls'], 'profiles' => ['create_admin']],
        ]
    ];

    public static function generateSpecificRules(
        string $field,
        string $type,
        Request $request,
        string $modelClass,
        string $modelName,
        object | null $model,
        string | null $relationClass,
        string | null $relationName,
        object | null $relationModel,
        string $locale,
        object | null $authUser,
        array $rule,
        string $modelTable,
        string | null $modelTranslationTable,
    ): array {
        $rules = [];
        if (in_array('disallow_urls', $rule['specific_rules'])) {
            if (
                !$authUser->isSuperAdmin() &&
                $request->$field !== $model->$field
            ) {
                $rules = array_merge($rules, [new DisallowURLs()]);
            }
        }

        return $rules;
    }
```

DisallowURLs.php

```php
<?php

namespace MyApp\Rules;

use Closure;
use Illuminate\Contracts\Validation\ValidationRule;

class DisallowURLs implements ValidationRule
{
    /**
     * Run the validation rule.
     *
     * @param  \Closure(string): \Illuminate\Translation\PotentiallyTranslatedString  $fail
     */
    public function validate(string $attribute, mixed $value, Closure $fail): void
    {
        if (str_contains($value, 'http:') || str_contains($value, 'https:') || str_contains($value, 'www.')) {
            $fail('validation.disallow_urls')->translate();
        }
    }
}
```

## 3. Profiles

The `'profiles'` option restricts access to specific fields based on user roles. If a user does not belong to the specified profile, the field is removed from the request data before execution. By default, only `super_admin` can modify all fields.

```php
    const VALIDATION_RULES = [
        'store' =>
        [
            'name' => ['laravel_rules' => ['required|string'], 'specific_rules' => ['unique_locale'], 'profiles' => ['create_admin']],
            'description' => ['laravel_rules' => ['required|string'], 'specific_rules' => ['disallow_urls'], 'profiles' => ['create_admin']],
            'premium' => ['laravel_rules' => ['required|boolean']],
        ]
    ];
```

# Returned output

By default, `index`, `bulkUpdate`, `relationIdex`, and `relationBulkUpdate` actions return a `simplified` output, while actions like `show`, `store`, `update`, `destroy``relationShow`, `relationUpdate`, `relationStore`, and `relationDestroy` return a `complete` output. 

You can configure the type of output returned for each execution type using `output:simplified`, `output:complete` or `output:extensive`. For more information, refer to the [output and return document](https://github.com/plsdomingos/laravel-dynamic-api/wiki/Output-and-Returns).

`laravel-dynamic-api.php`
```php
    'execution_types' => [
        'show' => [ 'output:simplified' ],
    ];
```

Locally in the model:
```php
    const EXECUTION_TYPES = [
        'index' => [ 'output:complete' ],
    ];
```

# HTTP codes

You can define the HTTP return code for each execution type using the `return` option. Available options are: `return:ok`, `return:create`, `return:bad_request`, `return:unauthorized`, `return:forbidden`, `return:not_found`, `return:not_acceptable`, and `return:unprocessable_entiry`. For more information, read the [output and return document](https://github.com/plsdomingos/laravel-dynamic-api/wiki/Output-and-Returns).

`laravel-dynamic-api.php`
```php
    'execution_types' => [
        'store' => [ 'output:ok' ],
    ];
```

Locally in the model:
```php
    const EXECUTION_TYPES = [
        'index' => [ 'output:forbidden' ],
    ];
```