# Scope

All [actions](https://laravel.com/docs/11.x/controllers#basic-controllers) handled by Laravel are supported, except for the `create` action, since Laravel Dynamic API does not handle the view part of Laravel.

FFrom the model, you can configure whether to allow, allow with restrictions, or block specific actions.

All possible configurations will be explained in detail below.

# Execution types

The execution type is defined dynamically using the name of the route. The file [`dynamic_routes.php`](https://github.com/plsdomingos/laravel-dynamic-api/blob/main/src/Routes/dynamic_routes.php) file includes all dynamic routes configured by default.

By default, the existing execution types are: `index`, `show`, `export`, `store`, `update`, `destroy`, `function`, `functionModel`, `bulkUpdate`, `bulkDestroy`, `relationIndex`, `relationShow`, `relationStore`, `relationUpdate`, `relationDestroy`, `relationFunction`, `relationBulkUpdate`, `relationBulkDestroy`, `relationFunctionModel`.

Crud Endpoints:

| Method | Route | Description |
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

Relation Crud Endpoints:

| Method | Route | Description |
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

# Generic validation

The function [`validateExecution`](https://github.com/plsdomingos/laravel-dynamic-api/blob/main/src/Traits/EngineValidationFunctions.php) is executed inside the constructor of the [ControllerExecution](https://github.com/plsdomingos/laravel-dynamic-api/blob/main/src/Controllers/ControllerExecution.php). This function does 4 validations:

1. If the execution type is allowed. By default, the index and show are allowed.
2. If authentication is needed to execute. By default, it's not needed.
3. If the user profile is allowed to execute. This validation is applied only if the authentication is needed, the super_admin profile is always allowed. By default, the index and show types are allowed for all profiles.
4. Personalized validations. Validations created by the user and configured inside the model.

Execute validations can be configured generically or specifically by type per model. Below it's possible to see how to configure these validations

## 1. Execution type allowed

### Generic configuration

The generic way to allow execution types is using the configuration file `laravel-dynamic-api.php`. The type name must be inserted inside the array field `execution_types`. If the execution type has options, it must be defined as a key with the respective array of options.

If not defined the `index` and `show` execution types are allowed by default. If defined, all kinds of allowed execution types must be inserted in the `execution_types` field.

Example:

```php
    'execution_types' => [
        // CRUD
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

### Specific configurations per model

Using the same logic but inside the model class. It's possible to create a constant called `EXECUTION_TYPES` where we can add some types to be allowed only for that model or replace the generic options.

Example:

```php
    const EXECUTION_TYPES = [
        'store' => [ /** OPTIONS */ ],
    ];
```

It's also possible block some types to be executed in some models using the constant `BLOCK_EXECUTION_TYPES`. In this case, it's a simple array with the execution type inside.

Example:

```php
    const BLOCK_EXECUTION_TYPES = [
        'store'
    ];
```

## 2. Authentication needed

The need for authentication is configured in the execution type options inside the model or the configuration file `backend-engine.php`. The option `'authentication'` means the authentication is mandatory to execute that specific type. 

Example:

```php
    const EXECUTION_TYPES = [
        'store' => [ 'authentication' => true ],
    ];
```

## 3. Profile allowed

It's possible to allow only specific profiles to execute some types. ´super_admin´ profile is always allowed. If you want to block the `super_admin` profile, please use the complex rules.

The option `'profiles'` must be an array with all allowed profiles inside. To run this validation, the authentication validation must be on.

Example:

```php
    const EXECUTION_TYPES = [
        'store' => [ 'authentication' => true, 'profiles' => ['school_admin'] ],
    ];
```

## 4. Personalized validations

Inside the model, it's possible to overwrite the function [`isAllowed`](https://github.com/plsdomingos/laravel-dynamic-api/blob/main/src/Models/Model.php) and create some personalized validation per model. By default the function return `true`, if returns `false`, the execution is not allowed.

# Request validation

Before executing any function the request is validated. By default, all PUT or POST requests have mandatory rules, but that can be allowed or disallowed per execution type. The rules are defined inside the model per execution type.

The option `'mandatory_rules'` in the execution type means the request validation rules are mandatory. If the rule is generic, this blocks the developers create executions without rules.

Example:

```php
    const EXECUTION_TYPES = [
        'store' => [ 'authentication' => true, 'profiles' => ['school_admin'], 'mandatory_rules' => true ],
    ];
```

## Validation rules

Inside the model, all fields to be validated must be inserted in the constant `VALIDATION_RULES` where the key is the execution type.
The difference between these rules and [laravel validation rules](https://laravel.com/docs/10.x/validation) is the additional rules that we can add and create dynamically and add or remove fields from the request depending on the profile.

All executions are made with the validated data. That means some fields from the request can be removed because of the validations.

All rules must be inside the constant `VALIDATION_RULES` with this structure:

```php
    const VALIDATION_RULES = [
        '/** Execution Type */' =>
        [
            '/** Field name */' => ['laravel_rules' => ['/** Laravel Rules */'], 'specific_rules' = ['/** Specific Rule */'], 'profiles' => ['/** Allowed profiles */']],
        ]
    ];
```

Example:

```php
    const VALIDATION_RULES = [
        'store' =>
        [
            'name' => ['laravel_rules' => ['required|string'], 'specific_rules' => ['unique_locale'], 'profiles' => ['school_admin']],
            'abbreviation' => ['laravel_rules' => ['required|string'], 'specific_rules' => ['unique_locale'], 'profiles' => ['school_admin']],
            'school_type_id' => ['laravel_rules' => ['required|integer|exists:school_types,id'], 'profiles' => ['school_admin']],
        ]
    ];
```


If only [laravel rules](https://laravel.com/docs/10.x/validation) are used it's not necessary respect the previous structure. It's possible define the rules with a string like explained in the laravel documentation.


The next two examples does the same validations:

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

### Specific rules

The specific rules can be generic or defined inside the model.

The generic rules defined are:

- `unique_locale`: This rule guarantees the field is not created or updated with the same value as others in the database

To create a specific rule in the model. The function [`generateSpecificRules`](https://github.com/plsdomingos/laravel-dynamic-api/blob/main/src/Models/Model.php), must be overwritten inside the model.

```php
    /**
     * Generate specific rules inside the model.
     */
    public static function generateSpecificRules(string $type, Request $request, array $rule): array
    {
        return [];
    }
```

### Profiles

This option removes some fields from the data if the user doesn't have the corresponding role. Leaving the option empty means only the `super_admin` can use that field.

# Other options

## Output

It's possible to define with kind of output is returned per execution type with the options `output:simplified`, `output:complete` or `output:extensive`. Know more about outputs by reading the [output and return document](https://github.com/eduwo/eduwo.ch-api-backend/wiki/Output-and-return).

## Return codes

It's possible to define the return HTTP code defining the option `return` per execution type. The available options are: `return:ok`, `return:create`, `return:bad_request`, `return:unauthorized`, `return:forbidden`, `return:not_found`, `return:not_acceptable` and `return:unprocessable_entiry`. Know more about return codes by reading the [output and return document](https://github.com/eduwo/eduwo.ch-api-backend/wiki/Output-and-return).
