# Embedding the MyTasks Component

At this point, we can test our MyTasks component. We just need to tell Livewire where to render it. This is also 
an opportunity to show off the versatility of Livewire components. You can use them in multiple ways!

## Make Sure the Required Services are Running

Before we test things, we'll need to make sure that the Docker Compose stack is running, which serves our PHP site. 
For our CSS styles to look right, we'll also need to make sure than the npm server is running in dev mode.

* ./vendor/bin/sail up -d
* ./vendor/bin/sail npm run dev

## Example 1: Inside the Breeze Dashboard

Breeze comes with a default dashboard. Out-of-the-box, the dashboard doesn't display anything except a message that
says "you're logged in!" As a quick test, we'll embed our Livewire component right on this dashboard.

* Open `resources/views/dashboard.blade.php`.
* Remove the line of code where we find `{{ __('You're logged in!) }}`.
* Replace it with: `<livewire:my-tasks />`.
  * This tells Livewire to render the component named either `my-tasks` or `MyTasks`.

## Example 2: As a Stand-Alone Page.

You can also render your component as a full page. In our case, we'll make use of the default layout provided by
Breeze.

* Add a route that points at the MyTasks component. Open `routes/web.php` and add the following anywhere above the `require` directive. Notice we're referencing the component class, _not_ a view! Also, notice that we're attaching the `auth` middleware so that only authenticated users can view this page.
  ```php
  Route::get('my-tasks', \App\Livewire\MyTasks::class)
    ->middleware(['auth'])
    ->name('my-tasks');
  ```
* If we were to visit `http://localhost/my-tasks` right now, it would fail. We first need to tell Livewire which layout to wrap our component in.
* Open `app/Livewire/MyTasks.php` and add the following attributes directly above the class name. The `Title` attribute just tells the layout what to put in the page's `<title>` tag. The `Layout` attribute says to use `resources/views/layouts/app.blade.php`.
  ```php
  #[Title('My Tasks')]
  #[Layout('layouts.app')]
  ```
* Visit http://localhost/my-tasks once logged in to see it in action!

## Add a link to the Breeze navigation bar.

We should make it easier for users to navigate to the My Tasks page.

* Open `resources/views/livewire/layout/navigation.blade.php`.
* Add the following to the bottom of the `<!-- Navigation Links -->` section. Notice the `wire:navigate` attribute. This will navigate to the component without causing a page refresh.
  ```html
  <div class="hidden space-x-8 sm:-my-px sm:ms-10 sm:flex">
      <x-nav-link :href="route('my-tasks')" :active="request()->routeIs('my-tasks')" wire:navigate>
          {{ __('My Tasks') }}
      </x-nav-link>
  </div>
  ```
* We should also add the following to the `<!-- Responsive Navigation Menu -->` section.
  ```html
  <x-responsive-nav-link :href="route('my-tasks')" :active="request()->routeIs('my-tasks')" wire:navigate>
    {{ __('My Tasks') }}
  </x-responsive-nav-link>
  ```