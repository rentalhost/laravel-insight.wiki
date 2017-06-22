# Eloquent: Query Scopes support

**Laravel Insight** can provides some auxiliary features to work with the concept of [query scopes](https://laravel.com/docs/5.4/eloquent#query-scopes) implemented by Laravel Framework.

It recognizes only scopes declared inside a child of `Eloquent\Model`.

## Reading context

 * **Scope declaration** is like `public function scopeFilterByAge($builder, $age)`;
 * **Scoped method** is like `$user->filterByAge(18)`;

## Features

 * It supports **code completion**, then it will recognize scope declarations as methods available on models;
 * By _ctrl+clicking_ on a **scoped method** the editor moves to **scope declaration**;