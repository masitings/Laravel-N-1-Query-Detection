# Eager Loading & N+1 Query Prevention

This reference guide is specifically designed to help the `laravel-n+1-query-detection` skill accurately identify, explain, and resolve N+1 query problems in Laravel applications.

## Supported Laravel Versions

This guide natively supports Laravel 10, 11, and 12. The strict mode protections and eager loading capabilities function universally across these versions.

## What is an N+1 Query Problem?

An N+1 query problem occurs when your application makes one database query to retrieve a collection of `$N` models, and then performs `$N` additional queries to retrieve a relationship for each of those models.

**Example of the Problem (Lazy Loading):**
```php
// 1 Query: SELECT * FROM posts;
$posts = Post::all();

// N Queries: SELECT * FROM authors WHERE id = ?
foreach ($posts as $post) {
    echo $post->author->name;
}
```
If there are 50 posts, this code executes 51 queries.

## Identifying N+1 Issues

When scanning user code, look for:
1. **Loops:** `foreach ($models as $model)`, `@foreach($items as $item)`, `array_map`, etc.
2. **Relationship Access within the Loop:** `$model->relationship`, `$model->relationship->property`.
3. **API Resources/Transformers:** `return ['author' => $this->author->name];` inside a Resource class that is returned as a collection.
4. **Inertia.js Serialization:** Passing an Eloquent model with `$appends` that execute database queries directly to `Inertia::render()`. The JSON serialization forces relation loading behind the scenes.

## Solutions (Eager Loading)

### 1. The `with()` Method (Standard Eager Loading)
Used when initially querying the models.

```php
// 2 Queries total: 
// 1. SELECT * FROM posts;
// 2. SELECT * FROM authors WHERE id IN (1, 2, 3...);
$posts = Post::with('author')->get();
```

**Multiple Relationships:**
```php
$posts = Post::with(['author', 'comments'])->get();
```

**Nested Relationships:**
```php
$posts = Post::with('comments.author')->get();
```

### 2. The `load()` Method (Lazy Eager Loading)
Used when the parent models have *already* been retrieved, but you realize you need a relationship later.

```php
$posts = Post::all(); // Retrieved elsewhere

// Later in the code...
$posts->load('author');
```

### 3. The `loadMissing()` Method
Useful to only load the relationship if it hasn't already been loaded. Good for generic service methods or components.

```php
public function renderPosts($posts)
{
    $posts->loadMissing('author');
    return view('posts.list', compact('posts'));
}
```

### 4. Eager Loading Specific Columns
To save memory, only load the columns you need from the related table. The `id` column MUST be included for Laravel to link the models.

```php
$posts = Post::with('author:id,name')->get();
```

## Advanced Prevention (Strict Mode)

Laravel 8.43+ introduced the ability to strictly prevent lazy loading. Recommend this to users to catch N+1 issues during development.

```php
// app/Providers/AppServiceProvider.php
use Illuminate\Database\Eloquent\Model;

public function boot(): void
{
    // Prevent lazy loading in non-production environments
    Model::preventLazyLoading(! app()->isProduction());
}
```

## Testing for N+1 Queries

When writing tests, developers can assert the number of queries executed. Recommend this if the user asks for testing strategies:

```php
// In a Pest or PHPUnit test...
$posts = Post::factory()->count(10)->create();

// Assert exactly 2 queries are run when accessing the page
$this->assertDatabaseCount(2, function () {
    $this->get('/posts');
});
```

## Inertia.js Considerations

When using Inertia.js (Vue/React/Svelte), the data you pass to `Inertia::render()` is automatically serialized to JSON. If you pass Eloquent models to Inertia without eager loading, and the models have accessors (`$appends`) that access relationships, or you're specifically transforming them via API Resources that access relationships, you will trigger an N+1 issue during the serialization phase before the response is ever sent to the frontend browser.

### Identifying N+1 in Inertia:
Look for code that passes collections directly to Inertia without eager loading:
```php
// Controller
public function index() {
    // Bad: if $posts has an accessor accessing an author, or uses a Resource that does
    return Inertia::render('Posts/Index', [
        'posts' => Post::latest()->get() 
    ]);
}
```

### The Fix:
Eager load the relationships *before* passing to Inertia:
```php
public function index() {
    // Good: Eager load author
    return Inertia::render('Posts/Index', [
        'posts' => Post::with('author')->latest()->get() 
    ]);
}
```
**Tip:** When working with Inertia, it is highly recommended to use Laravel's API Resources or a data transfer object (DTO) library to strictly define exactly what data is sent to the frontend, preventing accidental N+1 queries from hidden relationship access.
