# Error Handling

The package throws a single exception type and gives you a switch to silence
it. Reading a value never throws for a missing key — it returns the default.

## The exception

`InitPHP\DotENV\Exceptions\DotENVException` extends
`\InvalidArgumentException`, so existing `catch (\InvalidArgumentException $e)`
blocks keep working.

```
\InvalidArgumentException
 └── InitPHP\DotENV\Exceptions\DotENVException
```

## When `create()` throws

With `$debug` left at its default of `true`, `create()` throws a
`DotENVException` in each of these cases:

| Situation | Message (abridged) |
| --- | --- |
| A **directory** was given but contains no `.env`/`.env.php` | *…could not be found in the directory you specified.* |
| The path does not point at an existing file | *The "…" file could not be found.* |
| The file name is not `.env` or `.env.php` | *The file to be loaded must be a ".env" or ".env.php" file.* |
| The file exists but could not be read | *The "…" file could not be read.* |
| A `.env.php` file did not return an array | *The ".env.php" file must return an associative array.* |

`get()` / `env()` **never** throw for a missing key — they return the
`$default` (or `null`).

## Throwing style

Let it throw and decide what to do at the boundary:

```php
use InitPHP\DotENV\DotENV;
use InitPHP\DotENV\Exceptions\DotENVException;

try {
    DotENV::create('/etc/app/.env');
} catch (DotENVException $e) {
    // Configuration is required here — fail loudly.
    fwrite(STDERR, 'Could not load environment: ' . $e->getMessage() . "\n");
    exit(1);
}
```

## Best-effort style — `$debug = false`

Pass `false` as the second argument to turn **every** condition above into a
silent no-op. Nothing is thrown; nothing is defined for the missing/invalid
file:

```php
// Load it if it's there; ignore it if it isn't.
DotENV::create('/etc/app/.env', false);

// Layer an optional local override on top of a committed file:
DotENV::create(__DIR__ . '/.env');             // required — throws if missing
DotENV::create(__DIR__ . '/.env.local', false); // optional — silent if missing
```

This pairs naturally with immutability: load the optional, more-specific file
in best-effort mode, then the base file. See
[Loading & Precedence](Loading-and-Precedence#loading-more-than-once).

## A defensive bootstrap

A common pattern — require the base file, allow a local override, and surface
a clear message if the base is missing:

```php
use InitPHP\DotENV\DotENV;
use InitPHP\DotENV\Exceptions\DotENVException;

function bootstrapEnv(string $root): void
{
    try {
        DotENV::create($root . '/.env');
    } catch (DotENVException $e) {
        throw new RuntimeException(
            "Missing or unreadable .env in {$root}. Copy .env.example to .env.",
            0,
            $e
        );
    }

    // Optional, never fatal:
    DotENV::create($root . '/.env.local', false);
}
```

## Validating required keys yourself

The library does not enforce that specific keys exist — that's app policy.
A tiny guard:

```php
function requireEnv(string ...$names): void
{
    $missing = array_filter($names, static fn ($n) => DotENV::get($n) === null);
    if ($missing !== []) {
        throw new RuntimeException('Missing required env: ' . implode(', ', $missing));
    }
}

requireEnv('APP_KEY', 'DB_HOST', 'DB_NAME');
```

## Next steps

- [Loading & Precedence](Loading-and-Precedence) — the `$debug` flag in context
- [API Reference](API-Reference#dotenvexception) — the exception
- [Troubleshooting](Troubleshooting) — concrete failures and fixes
