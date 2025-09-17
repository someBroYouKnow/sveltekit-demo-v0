<script>
  let { task, onUpdateProgress, onDelete } = $props();
  
  let showProgressSlider = $state(false);
  let tempProgress = $state(task.progress);
  
  function handleProgressUpdate() {
    onUpdateProgress(tempProgress);
    showProgressSlider = false;
  }
  
  function formatDate(date) {
    return new Intl.DateTimeFormat('en-US', {
      month: 'short',
      day: 'numeric',
      year: 'numeric'
    }).format(date);
  }
  
  function getProgressColor(progress) {
    if (progress >= 80) return 'bg-green-500';
    if (progress >= 50) return 'bg-yellow-500';
    if (progress >= 25) return 'bg-orange-500';
    return 'bg-red-500';
  }
  
  function openUrl() {
    if (task.type === 'url') {
      window.open(task.content, '_blank', 'noopener,noreferrer');
    }
  }
</script>

<div class="bg-card border border-border rounded-lg p-6 hover:shadow-md transition-shadow">
  <!-- Card Header -->
  <div class="flex items-start justify-between mb-4">
    <div class="flex-1">
      <h3 class="font-heading font-semibold text-card-foreground text-lg mb-1 text-balance">
        {task.title}
      </h3>
      <div class="flex items-center gap-2 text-sm text-muted-foreground">
        {#if task.type === 'url'}
          <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13.828 10.172a4 4 0 00-5.656 0l-4 4a4 4 0 105.656 5.656l1.102-1.101m-.758-4.899a4 4 0 005.656 0l4-4a4 4 0 00-5.656-5.656l-1.1 1.1" />
          </svg>
          <span>URL Link</span>
        {:else}
          <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z" />
          </svg>
          <span>Text Task</span>
        {/if}
      </div>
    </div>
    
    <button
      onclick={onDelete}
      class="p-1 hover:bg-destructive/10 hover:text-destructive rounded transition-colors"
      aria-label="Delete task"
    >
      <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16" />
      </svg>
    </button>
  </div>
  
  <!-- Task Content -->
  <div class="mb-4">
    {#if task.type === 'url'}
      <button
        onclick={openUrl}
        class="text-primary hover:text-primary/80 text-sm break-all text-left transition-colors"
      >
        {task.content}
      </button>
    {:else}
      <p class="text-card-foreground text-sm leading-relaxed text-pretty">
        {task.content}
      </p>
    {/if}
  </div>
  
  <!-- Progress Section -->
  <div class="space-y-3">
    <div class="flex items-center justify-between">
      <span class="text-sm font-medium text-card-foreground">Progress</span>
      <span class="text-sm font-semibold text-card-foreground">{task.progress}%</span>
    </div>
    
    <!-- Progress Bar -->
    <div class="w-full bg-muted rounded-full h-2">
      <div 
        class="h-2 rounded-full transition-all duration-300 {getProgressColor(task.progress)}"
        style="width: {task.progress}%"
      ></div>
    </div>
    
    <!-- Progress Controls -->
    {#if showProgressSlider}
      <div class="space-y-3 p-3 bg-muted rounded-lg">
        <input
          type="range"
          min="0"
          max="100"
          bind:value={tempProgress}
          class="w-full h-2 bg-input rounded-lg appearance-none cursor-pointer slider"
        />
        <div class="flex gap-2">
          <button
            onclick={() => showProgressSlider = false}
            class="flex-1 px-3 py-1 text-sm border border-border rounded hover:bg-card transition-colors"
          >
            Cancel
          </button>
          <button
            onclick={handleProgressUpdate}
            class="flex-1 px-3 py-1 text-sm bg-primary text-primary-foreground rounded hover:bg-primary/90 transition-colors"
          >
            Update
          </button>
        </div>
      </div>
    {:else}
      <button
        onclick={() => {
          showProgressSlider = true;
          tempProgress = task.progress;
        }}
        class="w-full px-3 py-2 text-sm bg-primary/10 hover:bg-primary/20 text-primary rounded-lg transition-colors font-medium"
      >
        Update Progress
      </button>
    {/if}
  </div>
  
  <!-- Card Footer -->
  <div class="mt-4 pt-4 border-t border-border text-xs text-muted-foreground">
    <div class="flex justify-between">
      <span>Created: {formatDate(task.createdAt)}</span>
      <span>Updated: {formatDate(task.updatedAt)}</span>
    </div>
  </div>
</div>

<style>
  .slider::-webkit-slider-thumb {
    appearance: none;
    height: 16px;
    width: 16px;
    border-radius: 50%;
    background: rgb(var(--primary));
    cursor: pointer;
  }
  
  .slider::-moz-range-thumb {
    height: 16px;
    width: 16px;
    border-radius: 50%;
    background: rgb(var(--primary));
    cursor: pointer;
    border: none;
  }
</style>
