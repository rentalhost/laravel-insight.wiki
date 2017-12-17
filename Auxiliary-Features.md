# Eloquent: Query Scopes support

**Laravel Insight** can provides some auxiliary features to work with the concept of [query scopes](https://laravel.com/docs/master/eloquent#query-scopes) implemented by Laravel Framework.

It recognizes only scopes declared inside a child of `Eloquent\Model`.

## Reading context

 * **Scope declaration** is like `public function scopeFilterByAge($builder, $age)`;
 * **Scoped method** is like `$user->filterByAge(18)`;

## Features

 * It supports **code completion**, then it will recognize scope declarations as methods available on models;
 * By _ctrl+clicking_ on a **scoped method** the editor moves to **scope declaration**;

# Blade: folding support

Laravel have your own template engine, called [Blade](https://laravel.com/docs/master/blade). It offer some statements that have start and end, as `@if` and `@endif`. Unfortunatelly, PhpStorm have no native support to folding that. But now it is possible.

> **Important:** the last PhpStorm EAP now supports some statements natively. As in `0.3.2`, this plugin still will handle the following statements: `@else`, `@isset`, `@empty`, `@for`, `@foreach`, `@while`, `@section`, `@component`, `@slot`, `@verbatim`, `@php` and `@push`.

![image](https://user-images.githubusercontent.com/421851/27433046-3ece9396-5729-11e7-8d50-4fc22445abf2.png)

## Features

 * Support basically all foldable statements allowed on Blade (eg. `@if`, `@for`, `@while`, so on);
 * Support continuous statements types (eg. fold from `@if` to `@else`, then from `@else` to `@endif`);
 * Support to multiline Blade comments (eg. `{{-- multi \n line --}}`) (FR [#WI-39264](https://youtrack.jetbrains.com/issue/WI-39264)).
