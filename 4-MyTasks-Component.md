# Create the MyTasks Component

In Livewire, you can create reusable components, just like in other frameworks like Vue and React. 
Components have both a Blade view and a class that holds the component's properties and methods. These are typically
contained in two separate files, except for inline components. We'll use Artisan to create a component called MyTasks.
The MyTasks component will include a list of tasks for the currently authenticated user, and a text input field
that allows the authenticated user to add a task to the list. Through the magic of Livewire, all of this will be 
updated dynamically without the need for a full page refresh.

* Use Artisan to Scaffold the MyTasks Component
  ```bash
  ./vendor/bin/sail artisan make:livewire MyTasks
  ```
* You'll now have a couple new files. 
  * In `resources/views/livewire` you'll have `my-tasks.blade.php`, which is your view template.
  * In `app/livewire` you'll have `MyTasks.php`, which includes the class where the methods and properties that interact with your view will live.
* Open `app/livewire/MyTasks.php`.
* Add a property called `$taskLabel`. This will eventually be bound to an input field om the MyTasks view. Whatever you type into the input field will automatically be available in this PHP property. You might be tempted to give this property a scalar type like `string`, but don't! It isn't a string, but rather a Livewire object. Also, this property must be public. So, resist the urge to make it private!
  ```php
  public $taskLabel = '';
  ```
* Replace the boilerplate code in the `render()` method with the following. The `livewire.my-tasks` parameter tells PHP to look for a a view file at `/resources/views/livewire/my-tasks.blade.php`. Then, we create a context associative array with only one item called `tasks`. We use Eloquent to populate this context item with any rows from the `tasks` table where `user_id` is equal to the `id` of the currently authenticated user. 
  ```php
  public function render()
  {
    return view('livewire.my-tasks', [
      'tasks' => Task::where('user_id', Auth::id())->get()
    ]);
  }
  ```
* Create an `addTask()` method that will add a new task to the database. Remember that `$this->taskLabel` is bound to an input field (we've yet to create) in the MyTasks view. After we add our task, we must reset `$this->taskLabel` both here in PHP and in the client. The `reset()` method takes care of this.
  ```php
  public function addTask()
  {
      $task = new Task();
      $task->label = $this->taskLabel;
      $task->user_id = Auth::id();
      $task->save();

      $this->reset('taskLabel');
  }
  ```
* Add the `toggleComplete()` method. We first find the selected task by its ID. (The ID will be passed in from the client.) Next, we check to see if the currently authenticated user is allowed to update this task. This is using the policy we created in the previous section! Finally, we toggle the completed state of the task and set a date/time completed if the task is now complete.
  ```php
  public function toggleComplete($id)
  {
      $task = Task::findOrFail($id);
      if(Auth::user()->can('update', $task)) {
          $task->completed = !$task->completed;
          if ($task->completed) {
              $task->dateTimeCompleted = Carbon::now()->toDateTimeString();
          } else {
              $task->dateTimeCompleted = null;
          }
          $task->save();
      }
  }
  ```
* Finally, add a method that deletes tasks. Notice that, again, we're making use of our policy to determine if the authenticated user has permission to delete tasks.
  ```php
  public function deleteTask($id)
  {
      $task = Task::findOrFail($id);
      if(Auth::user()->can('delete', $task)) {
          $task->delete();
      }
  }
  ```