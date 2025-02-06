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

1. **Execution Type Allowed** – Checks if the execution type is allowed. By default, index and show are allowed.
2. **Authentication Requirement** – Verifies if authentication is required to execute the action. By default, no authentication is needed.
3. **User Profile Permissions** – Determines if the user's profile is allowed to execute the action. This validation is applied only if authentication is required. The super_admin profile is always allowed. By default, index and show actions are allowed for all profiles.
4. **Custom Validations** – Validations defined by the user and configured within the model.

Execute validations can be configured generically or specifically by type per model. Below it's possible to see how to configure these validations

## 1. Execution type allowed

Execution types can be configured in two ways:

* **Generic Configuration** – Defined in the `laravel-dynamic-api.php` configuration file, applying to all models.
* **Local (Per-Model) Configuration** – Defined inside individual models, overriding the generic settings.

By default all GET endpoints are allowed. PUT, POST, and DELETE are blocked.

### Generic configuration

The generic way to allow execution types is using the `laravel-dynamic-api.php` configuration file.

* To allow some execution type, the name of the action must be a key of the array `execution_types`.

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

By default, all GET endpoints don't need authentication. To execute a PUT, POST, and DELETE authentication is required.

Once again it's possible to configure generic or inside the model. The option is `'authentication'` and should be `true` or `false`. If `true` the authentication is needed, if `false` not.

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

By default, a `super_admin` can do all actions and can not be blocked. The GET actions are also allowed by default for all kind of profiles, PUT, POST, and DELETE are blocked by default.

The option `'profiles'` must be an array with all allowed profiles inside. Only actions with authentication will be validated by profile.

Example:

```php
    'execution_types' => [
        'update' => [ 'authentication' => true, 'profiles' => ['update_admin'] ],
    ];
```

```php
    const EXECUTION_TYPES = [
        'store' => [ 'authentication' => true, 'profiles' => ['create_admin'] ],
    ];
```

## 4. Custom Validations

Inside the model, it's possible to overwrite the function [`isAllowed`](https://github.com/plsdomingos/laravel-dynamic-api/blob/main/src/Models/Model.php) and create some personalized validation per model. By default the function returns `true`, if returns `false`, the execution is not allowed.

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

Before executing any function the request is validated. By default, PUT, and POST actions have mandatory rules.

It's possible to define if the rules are mandatory or not per execution type using the execution types options.

The option is `'mandatory_rules'` and it should be `true` or `false`. This blocks the developers allow some actions without rules.

Example:

```php
    'execution_types' => [
        'put' => [ 'authentication' => true, 'profiles' => ['update_admin'], 'mandatory_rules' => false ],
    ];
```

```php
    const EXECUTION_TYPES = [
        'store' => [ 'authentication' => true, 'profiles' => ['store_admin'], 'mandatory_rules' => true ],
    ];
```

The constant to define the validation rules is `VALIDATION_RULES` and needs to be defined model by model. It's not possible to define the rules globally.

The validations rules include three different groups of validations:

1. **Laravel Rules** - Laravel includes a lot of [validation rules](https://laravel.com/docs/11.x/validation). All of them can be defined in our validation rules
2. **Specific Rules** - It's possible to customize rules per field
3. **Profiles** - By `super_admin` can store or update all fields. To allow that for other profiles it's necessary to configure that field by field.

## 1. Validation rules

To know more about validation rules, please read Laravel documentation about [validation rules](https://laravel.com/docs/11.x/validation). If you use only Laravel validation rules you can add directly to the field without any extra parameters. For example the that two configurations do exactly the same:

```php
    const VALIDATION_RULES = [
        'store' =>
        [
            'name' => ['laravel_rules' => ['required|string']],
        ]
    ];
```

```php
    const VALIDATION_RULES = [
        'store' =>
        [
            'name' => 'required|string',
        ]
    ];
```

## 2. Specific rules

It's possible to create specific rules generic or specific per model. At this moment only one rule is defined generic:

- `unique_locale`: This rule guarantees the field is not created or updated with the same value as others in the database

To create a specific rule in the model. The function [`generateSpecificRules`](https://github.com/plsdomingos/laravel-dynamic-api/blob/main/src/Models/Model.php), must be overwritten inside the model.

For example, if you want to create a rule to disallow URLs in a specific field when the field changes except for super admins, you can create the rule like this:

MyModel.php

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

This option removes some fields from the data if the user doesn't have the corresponding role. Leaving the option empty means only the `super_admin` can use that field.

With this configuration, we make sure the field `premium` will not be updated if the authenticated user is not a `super_admin` even if it's sent on the request.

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

# Retunred output

By default, `index`, `bulkUpdate`, `relationIdex`, and `relationBulkUpdate` action returns a simplified output, `show`, `store`, `update`, `destroy``relationShow`, `relationUpdate`, `relationStore`, and `relationDestroy` returns a complete output. 

It's possible to define with kind of output is returned per execution type with the options `output:simplified`, `output:complete` or `output:extensive`. Know more about outputs by reading the [output and return document](https://github.com/plsdomingos/laravel-dynamic-api/wiki).

You can configure locally and generic 

```php
    'execution_types' => [
        'show' => [ 'output:simplified' ],
    ];
```

```php
    const EXECUTION_TYPES = [
        'index' => [ 'output:complete' ],
    ];
```

# HTTP codes

It's possible to define the return HTTP code defining the option `return` per execution type. The available options are: `return:ok`, `return:create`, `return:bad_request`, `return:unauthorized`, `return:forbidden`, `return:not_found`, `return:not_acceptable` and `return:unprocessable_entiry`. Know more about return codes by reading the [output and return document](https://github.com/plsdomingos/laravel-dynamic-api/wiki).

You can configure locally and generic 

```php
    'execution_types' => [
        'store' => [ 'output:ok' ],
    ];
```

```php
    const EXECUTION_TYPES = [
        'index' => [ 'output:forbidden' ],
    ];
```