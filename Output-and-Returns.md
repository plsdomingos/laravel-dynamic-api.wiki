# Scope

This document explains how outputs work, how to configure them, and how to manage HTTP return codes in the Laravel Dynamic API.

# Output Formats

The API supports both JSON and XML formats for requests and responses. By default, JSON is used. To send and receive XML, you must include the following header in your request:

```
Accept: application/xml
```

You can control which models support XML by configuring the `accept_xml` variable in the `laravel-dynamic-api.php` configuration file.

This field is mandatory but accepts `'*'` to enable XML support for all models.

```php
    'accept_xml' => [
        'school',
    ],
```

# Output Types

There are three types of outputs: `simplified`, `complete`, and `extensive`.

- `simplified`: Returns only the configured fields.
- `complete`: Returns all fields, all appended fields, and relationship counts.
- `extensive`: Returns all fields, all appended fields, and all relationships.

## Default Execution Types and HTTP Codes

By default, execution types return the following outputs and HTTP codes:

| Execution | Output | HTTP Code |
| - | - | - |
| `index` | `simplified` | 200 |
| `show` | `complete` | 200 |
| `store` | `complete` | 204 |
| `update` | `complete` | 204 |
| `destroy` | `simplified` | 200 |
| `bulkUpdate` | `simplified` | 200 |
| `bulkDestroy` | `simplified` | 200 |
| `relationIndex` | `simplified` | 200 |
| `relationShow` | `complete` | 200 |
| `relationUpdate` | `complete` | 204 |
| `relationStore` | `complete` | 204 |
| `relationBulkUpdate` | `simplified` | 200 |
| `relationBulkDestroy` | `simplified` | 200 |
| `relationDestroy` | `simplified` | 200 |
| `function` | Custom Output | 200 |
| `functionModel` | Custom Output | 200 |
| `relationFunction` | Custom Output | 200 |
| `relationFunctionModel` | Custom Output | 200 |

# Output Configuration

You can customize which fields are included in the outputs. Before proceeding, ensure you have read the [model configuration guide](https://github.com/plsdomingos/laravel-dynamic-api/wiki/Create-&-Configure).

## Simplified Output

The `simplified` output is defined in the model using three constants:

- `SIMPLIFIED_FIELDS`: Specifies which fields to return from `FIELDS` and `APPEND_FIELDS`.
- `SIMPLIFIED_WITH_FIELDS`: Specifies which relations to return from `WITH_FIELDS`.
- `SIMPLIFIED_WITH_COUNT_FIELDS`: Specifies which relationship counts to return from `WITH_FIELDS`.

## Complete Output

The `complete` output is defined using two constants:

- `COMPLETE_WITH_FIELDS`: Specifies which relations to include from `WITH_FIELDS`.
- `COMPLETE_HIDDEN_FIELDS`: Specifies which fields should be hidden.

By default, all fields, translations, appended values, and counts are included.

## Extensive Output

The `extensive` output is defined using one constant:

- `EXTENSIVE_HIDDEN_FIELDS`: Specifies which fields should be hidden.

By default, all fields, translations, appended values, counts, and relationships are included.

> ⚠️ **Warning**: Using `extensive` output may cause performance issues due to the large amount of data returned.

# Example Configuration

```php
<?php

namespace App\Models;

use Carbon\Carbon;
use Illuminate\Database\Eloquent\Relations\BelongsTo;
use Illuminate\Database\Eloquent\Relations\HasMany;
use Illuminate\Database\Eloquent\SoftDeletes;
use LaravelDynamicApi\Models\Model;

class Example extends Model
{
    use SoftDeletes;

    protected $fillable = Example::FIELDS;
    const FIELDS = [
        ...Model::FIELDS,
        ...Example::TRANSLATED_FIELDS,
        'id',
        'email',
        'premium',
    ];
    protected $translatedAttributes = Example::TRANSLATED_FIELDS;
    const TRANSLATED_FIELDS = [
        ...Model::TRANSLATED_FIELDS,
        'name',
    ];

    protected $appends = Example::APPEND_FIELDS;
    const APPEND_FIELDS = [
        ...Model::APPEND_FIELDS,
        'name_and_email',
        'is_updated',
    ];

    protected $casts = Example::CAST;
    const CAST = [
        ...Model::CAST,
        'premium' => 'boolean',
    ];

    const WITH_FIELDS = [
        ...Model::WITH_FIELDS,
        'example_belongs_to',
        'example_has_many',
    ];

    protected $attributes = [
        'premium' => false,
    ];

    // SIMPLIFIED
    const SIMPLIFIED_FIELDS = [
        ...Model::SIMPLIFIED_FIELDS,
        ...Example::FIELDS,
        'name_and_email'
    ];

    // COMPLETE
    const COMPLETE_HIDDEN_FIELDS = [
        ...Model::COMPLETE_HIDDEN_FIELDS,
        'email',
    ];
    const COMPLETE_WITH_FIELDS = [
        ...Model::COMPLETE_WITH_FIELDS,
        'example_belongs_to'
    ];

    // EXTENSIVE
    const EXTENSIVE_HIDDEN_FIELDS = [
        ...Model::EXTENSIVE_HIDDEN_FIELDS,
        'example_belongs_to_count'
    ];

    // APPENDS
    public function getNameAndEmailAttribute(): string
    {
        return $this->name . ' <' . $this->email . '>';
    }

    public function getIsUpdatedlAttribute(): bool
    {
        return $this->updated_at > Carbon::today()->subMonths(6);
    }

    // RELATIONS
    public function example_belongs_to(): BelongsTo
    {
        return $this->belongsTo(ExampleBelongsTo::class);
    }

    public function example_has_many(): HasMany
    {
        return $this->hasMany(ExampleHasMany::class);
    }
}
```

### Example API Responses

#### `GET /api/example`

```json
[
    {
        "id": 1,
        "email": "example1@example.com",
        "premium": true,
        "name": "example 1",
        "name_and_email": "example 1 <example1@example.com>"
    }
]
```

#### `GET /api/example/1`

```json
{
    "id": 1,
    "premium": true,
    "name": "example 1",
    "name_and_email": "example 1 <example1@example.com>",
    "example_belongs_to_count": 5,
    "example_has_many": 2,
    "example_belongs_to": { [... ] }
}
```

#### `GET /api/example/1?output=extensive`

```json
{
    "id": 1,
    "premium": true,
    "name": "example 1",
    "name_and_email": "example 1 <example1@example.com>",
    "example_has_many": 2,
    "example_belongs_to": { [... ] },
    "example_has_many_to": { [... ] }
}
```

# Additional Output Configurations

### Always Hidden Fields

Some fields should always be hidden, even if explicitly requested. You can configure them using the `ALWAYS_HIDDEN` constant. This restriction is ignored for `super_admin` users.

```php
const ALWAYS_HIDDEN = ['email'];
```

### CDATA Fields (For XML Output)

Certain fields, such as those containing HTML, need to be wrapped in CDATA when returning XML. Define these fields using `CDATA_FIELDS`.

```php
const CDATA_FIELDS = ['description'];
```

# Execution Type Output Configuration

You can specify a default output type for each execution type by adding `output:simplified`, `output:complete`, or `output:extensive` in the execution type options. See the [execution types guide](https://github.com/plsdomingos/laravel-dynamic-api/wiki/Execution-types#returned-output) for more details.

# HTTP Codes

Each request returns an HTTP code. You can override the default codes for execution types in the configuration. See the [execution types guide](https://github.com/plsdomingos/laravel-dynamic-api/wiki/Execution-types#http-codes) for details.

## Return Functions

To ensure proper responses, use the predefined return functions:

- `returnOk()` → HTTP 200 OK
- `returnCreate()` → HTTP 201 Created
- `returnBadRequest()` → HTTP 400 Bad Request
- `returnUnauthorized()` → HTTP 401 Unauthorized
- `returnForbidden()` → HTTP 403 Forbidden
- `returnNotFound()` → HTTP 404 Not Found
- `returnNotAcceptable()` → HTTP 406 Not Acceptable
- `returnUnprocessableEntity()` → HTTP 422 Unprocessable Entity

# Customizing HTTP Codes

You can configure the default HTTP response codes for each execution type using options such as `return:ok`, `return:create`, `return:bad_request`, `return:unauthorized`, `return:forbidden`, `return:not_found`, `return:not_acceptable`, and `return:unprocessable_entity`.

---

This revision improves clarity, corrects grammar, and makes the document easier to understand while maintaining technical accuracy. Let me know if you need further refinements!

