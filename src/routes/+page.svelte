<script>
  import TaskCard from '$lib/components/TaskCard.svelte';
  import AddTaskModal from '$lib/components/AddTaskModal.svelte';
  import ProgressOverview from '$lib/components/ProgressOverview.svelte';
  
  let tasks = $state([
    {
      id: 1,
      title: 'Learn SvelteKit',
      type: 'text',
      content: 'Complete the SvelteKit tutorial and build a project',
      progress: 75,
      createdAt: new Date('2024-01-15'),
      updatedAt: new Date('2024-01-20')
    },
    {
      id: 2,
      title: 'Read Programming Book',
      type: 'url',
      content: 'https://example.com/programming-book',
      progress: 40,
      createdAt: new Date('2024-01-10'),
      updatedAt: new Date('2024-01-18')
    }
  ]);
  
  let showAddModal = $state(false);
  
  function addTask(taskData) {
    const newTask = {
      id: Date.now(),
      ...taskData,
      progress: 0,
      createdAt: new Date(),
      updatedAt: new Date()
    };
    tasks = [...tasks, newTask];
    showAddModal = false;
  }
  
  function updateTaskProgress(taskId, newProgress) {
    tasks = tasks.map(task => 
      task.id === taskId 
        ? { ...task, progress: newProgress, updatedAt: new Date() }
        : task
    );
  }
  
  function deleteTask(taskId) {
    tasks = tasks.filter(task => task.id !== taskId);
  }
</script>

<div class="space-y-8">
  <!-- Header Section -->
  <div class="flex items-center justify-between">
    <div>
      <h2 class="text-3xl font-heading font-bold text-foreground">Your Goals</h2>
      <p class="text-muted-foreground mt-1">Track your progress and achieve your objectives</p>
    </div>
    
    <button 
      onclick={() => showAddModal = true}
      class="bg-primary hover:bg-primary/90 text-primary-foreground px-6 py-3 rounded-lg font-medium transition-colors flex items-center gap-2"
    >
      <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4v16m8-8H4" />
      </svg>
      Add Task
    </button>
  </div>
  
  <!-- Progress Overview -->
  <ProgressOverview {tasks} />
  
  <!-- Tasks Grid -->
  <div class="grid gap-6 md:grid-cols-2 lg:grid-cols-3">
    {#each tasks as task (task.id)}
      <TaskCard 
        {task} 
        onUpdateProgress={(progress) => updateTaskProgress(task.id, progress)}
        onDelete={() => deleteTask(task.id)}
      />
    {/each}
    
    {#if tasks.length === 0}
      <div class="col-span-full text-center py-12">
        <div class="w-16 h-16 bg-muted rounded-full flex items-center justify-center mx-auto mb-4">
          <svg class="w-8 h-8 text-muted-foreground" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z" />
          </svg>
        </div>
        <h3 class="text-lg font-medium text-foreground mb-2">No tasks yet</h3>
        <p class="text-muted-foreground mb-4">Start by adding your first goal or task to track</p>
        <button 
          onclick={() => showAddModal = true}
          class="bg-primary hover:bg-primary/90 text-primary-foreground px-4 py-2 rounded-lg font-medium transition-colors"
        >
          Add Your First Task
        </button>
      </div>
    {/if}
  </div>
</div>

{#if showAddModal}
  <AddTaskModal 
    onAdd={addTask}
    onClose={() => showAddModal = false}
  />
{/if}
