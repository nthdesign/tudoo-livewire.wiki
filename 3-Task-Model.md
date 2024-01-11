# Create the Task Model

Models give us both a database record and PHP class to represent a given piece of data. We're going to create a model
to represent a task.

* Use Artisan to create a Task model.
  ```bash
  ./vendor/bin/sail artisan make:model Task --migration
  ```
* We'll add some columns by adding them to the migration for the model. In your IDE, open `database/migrations` and open the file that ends in `create_tasks_table.php`. Add the _label_, _completed_, and _dateTimeCompleted_ definitions to the `CreateTasksTable::up()` method as shown below. Finally, add the `user_id` definition. Notice that this is a foreign key definition. It is related to the `users` table which was created during the Laravel Breeze migration.
  ```php
  public function up()
  {
    Schema::create('tasks', function (Blueprint $table) {
      $table->id();
      $table->string('label');
      $table->boolean('completed')->default(false);
      $table->timestamp('dateTimeCompleted')->nullable();
      $table->foreignId('user_id')->nullable()->constrained();
      $table->timestamps();
    });
  }
  ```
* At this point, no changes have been made to the MySQL database. To "apply" our changes, we'll run Artisan's migrate command from the terminal:
  ```bash
  ./vendor/bin/sail artisan migrate
  ```
  
# Generate an Authorization Policy

Now that we have a Task model, we'll want to apply some policies that govern how users can view and change records for 
that model. Laravel policies give us a centralized way to do this.

* Generate the TaskPolicy. The --model=Task directive will automatically generate a class with example methods for _create_, _update_, _delete_, etc... Please note, you still need to decide how to implement policies! Models (and Eloquent) don't respect these policies on their own. 
  ```bash
  ./vendor/bin/sail artisan make:policy TaskPolicy --model=Task
  ```
* In `app/Policies/TaskPolicy.php` fill in the example methods as follows:
  ```bash
  public function viewAny(User $user): bool
  {
      return false;
  }

  public function view(User $user, Task $task): bool
  {
      return $user->id === $task->user_id;
  }

  public function create(User $user): bool
  {
      return true;
  }

  public function update(User $user, Task $task): bool
  {
      return $user->id === $task->user_id;
  }

  public function delete(User $user, Task $task): bool
  {
      return $user->id === $task->user_id;
  }

  public function restore(User $user, Task $task): bool
  {
      return $user->id === $task->user_id;
  }

  public function forceDelete(User $user, Task $task): bool
  {
      return $user->id === $task->user_id;
  }
  ```