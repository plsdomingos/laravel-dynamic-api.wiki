# Scope

Document scope is to explain how outputs work and how to configure the outputs and the return HTTP codes.

# Outputs formats

The engine is ready to accept and return JSON and XML. JSON is accepted and returned by default, to send and return XML values it's necessary to put on the request header the parameter:

```
accept: application/xml
```

It's possible to control wicht models are ready to read or accept XML using the variable `accept_xml` inside the `backend-engine.php` configuration file.

This field is mandatory but accepts the value `'*'`, which means all models accept XML.

```php
    'accept_xml' => [
        'school',
    ],
```

# Output types

Existing three types of outputs: `simplified`, `complete` and `extensive`.

In general words we can say:

- `simplified` only returns the configured fields
- `complete` returns all fields, appends and the count with fields
- `extensive` returns all fields, all appends and all with fields.

By default, the [execution types](https://github.com/eduwo/eduwo.ch-api-backend/wiki/Execution-types,-configuration-and-validations) outputs and return HTTP codes are:

- `index` returns the `simplified` field with the HTTP code 200
- `show` returns the `complete` fields with the HTTP code 200
- `store` returns the `complete` fields with the HTTP code 204
- `update` returns the `complete` fields with the HTTP code 204
- `destroy` returns the `simplified` fields with the HTTP code 200

# Output configurations

It's possible to add or remove fields from the outputs. Before read this make sure that you read the document about the [model configuration](www.XXXXXXXXXXXXXXXXXXXXXXX.com)

## Simplified

The `simplified` output is configured inside the model using 4 array constants `SIMPLIFIED_FIELDS`, `SIMPLIFIED_VISIBLE_FIELDS`, `SIMPLIFIED_WITH_FIELDS` and `SIMPLIFIED_WITH_COUNT_FIELDS`.

- `SIMPLIFIED_FIELDS` - The desired fields to return that are in the constant `FIELDS`.
- `SIMPLIFIED_VISIBLE_FIELDS` - The desired fields to return that are in the constants `TRANSLATED_FIELDS` and/or `APPEND_FIELDS`.
- `SIMPLIFIED_WITH_FIELDS` - The desired relations to return that are in the constant `WITH_FIELDS`.
- `SIMPLIFIED_WITH_COUNT_FIELDS` - The desired relations count to return that are in the constant `WITH_FIELDS`.

Example:
```php
    const SIMPLIFIED_FIELDS = ['id', 'created_at'];

    const SIMPLIFIED_VISIBLE_FIELDS = ['name', 'public_url'];

    const SIMPLIFIED_WITH_FIELDS = [];

    const SIMPLIFIED_WITH_COUNT_FIELDS = ['experts'];
```

## Complete

The `complete` output is configured inside the model using 2 array constants `COMPLETE_WITH_FIELDS` and `COMPLETE_HIDDEN_FIELDS`. Because the fields, translations, appends and counts are included by default, it's only necessary to add the with fields and the hidden fields if we want to hide something.

- `COMPLETE_WITH_FIELDS` - The desired relations to return that are in the constant `WITH_FIELDS`.
- `COMPLETE_HIDDEN_FIELDS` - The fields to hide from the output.

Example:

```php
    const COMPLETE_WITH_FIELDS = ['courses'];

    const COMPLETE_HIDDEN_FIELDS = ['public_email'];
```

## Extensive

The `extensive` output is configured inside the model using 1 array constant `EXTENSIVE_HIDDEN_FIELDS`. Because the fields, translations, appends, counts and with are included by default, it's only necessary to hidden fields if we want to hide something.

This output can cause big performance issues.

Example:

```php
    const EXTENSIVE_HIDDEN_FIELDS= ['name', 'experts_count', 'courses'];
```

## Other output configurations

### Always hidden

Some fields we don't want to return event configured to be returned, for example, the user's email. Inside the model, it's possible to configure that using the constant `ALWAYS_HIDDEN`. This constant is ignored if the user is a `super_admin`.

Example:

```php
    const ALWAYS_HIDDEN = ['email', 'phone'];
```

### CADATA fields

Because the engine is ready to return XML, it's necessary to tell what fields are CADATA, for example, the descriptions usually have HTML tags, those fields need to be in this constant in order to return in a good format. The constant name is `CADATA_FIELDS`.

Example:

```php
    const CADATA_FIELDS = ['description];
```

## [Execution types](https://github.com/eduwo/eduwo.ch-api-backend/wiki/Execution-types,-configuration-and-validations) output configurations

It's possible to configure the kind of output is returned by default per execution type. It's possible to add the options `output:simplified`, `output:complete` or `output:extensive` inside the execution type options. Check the [execution types document](https://github.com/eduwo/eduwo.ch-api-backend/wiki/Execution-types,-configuration-and-validations) to know more about that.

Inside the configuration field `backend-engine.php` 

# Return types

As explained before by default, the [execution types](https://github.com/eduwo/eduwo.ch-api-backend/wiki/Execution-types,-configuration-and-validations) outputs and return HTTP codes are:

- `index` returns the `simplified` field with the HTTP code 200
- `show` returns the `complete` fields with the HTTP code 200
- `store` returns the `complete` fields with the HTTP code 204
- `update` returns the `complete` fields with the HTTP code 204
- `destroy` returns the `simplified` fields with the HTTP code 200

It's possible to configure this generic or by model using the available return functions.

## Available return Functions

Each function returns a different HTTP code.

- `returnOk` Return HTTP OK (200).
- `returnCreate` Return HTTP CREATED (201).
- `returnBadRequest` Return HTTP BAD REQUEST (400).
- `returnUnauthorized` Return HTTP UNAUTHORIZED (401).
- `returnForbidden` Return HTTP FORBIDDEN (403).
- `returnNotFound` Return HTTP HTTP NOT FOUND (404).
- `returnNotAcceptable` Return HTTP HTTP NOT ACCEPTABLE (406).
- `returnUnprocessableEntity` Return HTTP UNPROCESSABLE ENTITY (422).

## [Execution types](https://github.com/eduwo/eduwo.ch-api-backend/wiki/Execution-types,-configuration-and-validations) output configurations

It's possible to configure the HTTP code to be returned by default or for a specific model per execution type. It's possible to add the options `return:ok`, `return:create`, `return:bad_request`, `return:unauthorized`, `return:forbidden`, `return:not_found`, `return:not_acceptable` and `return:unprocessable_entiry`.