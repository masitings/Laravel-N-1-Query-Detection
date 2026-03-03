# Laravel N+1 Query Detection Skill

This agentic skill empowers your AI assistant to detect, analyze, and resolve N+1 database query issues in modern Laravel applications. It uses deep knowledge of the Eloquent ORM to recognize inefficient lazy-loaded relationships and suggests optimized eager-loading solutions.

## Overview

- **Supported Laravel Versions:** Laravel 10, 11, and 12
- **Supported PHP Versions:** PHP 8.2+
- **Target Contexts:** Controllers, Blade Templates, API Resources, Livewire Components, and Inertia.js Responses.

## How it Works

The assistant automatically invokes this skill when it detects that you are working with Laravel and discussing database performance, Eloquent relationships, or eager loading. 

When the skill is active, the agent will:
1. **Analyze Data Sources:** Find where models are being retrieved.
2. **Scan for Lazy Loading:** Look for `$model->relationship->property` accesses inside loops or serialization pipelines (like `Inertia::render()`).
3. **Trace Back & Fix:** Provide optimized queries using `with()`, `load()`, or `loadMissing()`.
4. **Suggest Strict Mode:** Recommend enabling `Model::preventLazyLoading(! app()->isProduction())` in your `AppServiceProvider`.

## How to Use the Skill

### Implicit Triggering
You do not need to do anything special. The agent will automatically use this skill if you use certain trigger phrases. 
For example, you can simply ask the assistant:
- *"I'm seeing too many queries on the posts index page, can you optimize it?"*
- *"Can you review this Blade template for N+1 performance issues?"*
- *"Why is Inertia loading my database so heavily on this route?"*
- *"Please check my controller for lazy loading issues."*

### Explicit Triggering
If you want to guarantee that the agent uses this skill, you can @-mention the skill file directly in your request:
- *"@[.agent/skills/laravel-n+1-query-detection/SKILL.md] Can you audit the `app/Http/Controllers/DashboardController.php` file?"*

## Integration with API Resources and Inertia.js

N+1 issues are notoriously sneaky in API-driven apps and Inertia.js, because the JSON serialization happens automatically. This skill is specifically trained to look out for:
- API Resources returning `$this->relationship->property`.
- `Inertia::render()` calls passing Eloquent collections where models have `$appends` accessors that utilize relationships.

## Integration with Laravel Specialist

This skill is designed to work hand-in-hand with the overarching `laravel-specialist` skill. While `laravel-specialist` provides the general foundation for models and architecture, `laravel-n+1-query-detection` leaps into action specifically when query optimization is needed. It automatically accesses the Eloquent reference materials from the base Laravel specialist skill.
