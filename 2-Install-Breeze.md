# Install Breeze

We'll use Laravel Breeze to implement authentication features like logging in and account registration. Documentation for Breeze can be found here: https://laravel.com/docs/10.x/starter-kits#breeze-and-livewire.

* Install Breeze using Composer.
  ```bash
  ./vendor/bin/sail composer require laravel/breeze --dev
  ```
* Next we'll use Artisan to publish Breeze's routes, views, and controllers. When prompted, choose _Livewire (Volt Class API) with Alpine_. To keep things simple, select _No_ for dark mode support. I'll choose _PHPUnit_ for my testing framework.
  ```bash
  ./vendor/bin/sail artisan breeze:install
  ./vendor/bin/sail npm install
  ./vendor/bin/sail npm run dev
  ```
  
* Run Artisan's migrate command to run Breeze's database migrations. This will, among other things, create the `users` table.
  ```bash
  ./vendor/bin/sail artisan migrate
  ```
  
* Breeze includes Tailwind, a CSS framework. Tailwind uses npm to bundle and minify your CSS. As such, we'll need to do an npm install and run the npm dev server.
  ```bash
  ./vendor/bin/sail npm install
  ./vendor/bin/sail npm run dev
  ```

## Is it working?
At this point, you should be able to visit http://localhost, click the _register_ link in the upper-right corner of the page, create an account, and log in. After doing so, you should see your dashboard.  