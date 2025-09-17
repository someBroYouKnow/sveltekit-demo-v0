<script lang="ts">
  import { onMount } from 'svelte';
  
  let { onAdd, onClose } = $props();
  
  let title = $state('');
  let type = $state('text');
  let content = $state('');
  let errors = $state({});
  
  function validateForm() {
    errors = {};
    
    if (!title.trim()) {
      errors.title = 'Title is required';
    }
    
    if (!content.trim()) {
      errors.content = type === 'url' ? 'URL is required' : 'Description is required';
    }
    
    if (type === 'url' && content.trim()) {
      const urlPattern = /^(https?:\/\/)?([\da-z\.-]+)\.([a-z\.]{2,6})([\/\w \.-]*)*\/?$/i;
      const trimmedContent = content.trim();
      
      // Check if it's a valid URL pattern or can be made into one
      if (!urlPattern.test(trimmedContent)) {
        // Try adding https:// and test again
        if (!urlPattern.test('https://' + trimmedContent)) {
          errors.content = 'Please enter a valid URL (e.g., example.com or https://example.com)';
        }
      }
    }
    
    return Object.keys(errors).length === 0;
  }
  
  function handleSubmit(e) {
    e.preventDefault();
    
    if (validateForm()) {
      let processedContent = content.trim();
      
      if (type === 'url' && processedContent && !processedContent.startsWith('http://') && !processedContent.startsWith('https://')) {
        processedContent = 'https://' + processedContent;
      }
      
      onAdd({
        title: title.trim(),
        type,
        content: processedContent
      });
      
      // Reset form
      title = '';
      content = '';
      type = 'text';
      errors = {};
    }
  }
  
  function handleBackdropClick(e) {
    if (e.target === e.currentTarget) {
      onClose();
    }
  }
  
  function handleKeyDown(e) {
    if (e.key === 'Escape') {
      onClose();
    }
  }
  
  onMount(() => {
    // Initialize form state if needed
  });
</script>

<!-- Modal Backdrop -->
<div 
  class="fixed inset-0 bg-black/50 flex items-center justify-center p-4"
  style="z-index: 9999;"
  onclick={handleBackdropClick}
  tabindex="0"
  onkeydown={handleKeyDown}
  role="dialog"
  aria-modal="true"
  aria-labelledby="modal-title"
>
  <!-- Using explicit background colors and higher z-index for better visibility -->
  <div class="bg-white dark:bg-gray-800 rounded-lg shadow-xl w-full max-w-md border border-gray-200 dark:border-gray-700">
    <!-- Modal Header -->
    <div class="flex items-center justify-between p-6 border-b border-gray-200 dark:border-gray-700">
      <h3 id="modal-title" class="text-lg font-semibold text-gray-900 dark:text-white">Add New Task</h3>
      <button 
        onclick={onClose}
        class="p-1 hover:bg-gray-100 dark:hover:bg-gray-700 rounded-lg transition-colors text-gray-500 dark:text-gray-400"
        aria-label="Close modal"
      >
        <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
        </svg>
      </button>
    </div>
    
    <!-- Modal Body -->
    <form onsubmit={handleSubmit} class="p-6 space-y-4">
      <!-- Task Title -->
      <div>
        <label for="title" class="block text-sm font-medium text-gray-700 dark:text-gray-300 mb-2">
          Task Title
        </label>
        <input
          id="title"
          type="text"
          bind:value={title}
          placeholder="Enter your goal or task title"
          class="w-full px-3 py-2 bg-white dark:bg-gray-700 border border-gray-300 dark:border-gray-600 rounded-lg focus:outline-none focus:ring-2 focus:ring-cyan-500 text-gray-900 dark:text-white placeholder:text-gray-500 dark:placeholder:text-gray-400"
          class:border-red-500={errors.title}
        />
        {#if errors.title}
          <p class="text-red-500 text-sm mt-1">{errors.title}</p>
        {/if}
      </div>
      
      <!-- Task Type -->
      <fieldset>
        <legend class="block text-sm font-medium text-gray-700 dark:text-gray-300 mb-2">
          Task Type
        </legend>
        <div class="flex gap-4">
          <label class="flex items-center">
            <input
              type="radio"
              bind:group={type}
              value="text"
              class="sr-only"
            />
            <div class="flex items-center gap-2 px-4 py-2 rounded-lg border border-gray-300 dark:border-gray-600 cursor-pointer transition-colors"
                 class:bg-cyan-500={type === 'text'}
                 class:text-white={type === 'text'}
                 class:hover:bg-gray-50={type !== 'text'}
                 class:dark:hover:bg-gray-700={type !== 'text'}
                 class:text-gray-700={type !== 'text'}
                 class:dark:text-gray-300={type !== 'text'}>
              <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z" />
              </svg>
              Text
            </div>
          </label>
          
          <label class="flex items-center">
            <input
              type="radio"
              bind:group={type}
              value="url"
              class="sr-only"
            />
            <div class="flex items-center gap-2 px-4 py-2 rounded-lg border border-gray-300 dark:border-gray-600 cursor-pointer transition-colors"
                 class:bg-cyan-500={type === 'url'}
                 class:text-white={type === 'url'}
                 class:hover:bg-gray-50={type !== 'url'}
                 class:dark:hover:bg-gray-700={type !== 'url'}
                 class:text-gray-700={type !== 'url'}
                 class:dark:text-gray-300={type !== 'url'}>
              <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13.828 10.172a4 4 0 00-5.656 0l-4 4a4 4 0 105.656 5.656l1.102-1.101m-.758-4.899a4 4 0 005.656 0l4-4a4 4 0 00-5.656-5.656l-1.1 1.1" />
              </svg>
              URL
            </div>
          </label>
        </div>
      </fieldset>
      
      <!-- Task Content -->
      <div>
        <label for="content" class="block text-sm font-medium text-gray-700 dark:text-gray-300 mb-2">
          {type === 'url' ? 'URL Link' : 'Description'}
        </label>
        {#if type === 'text'}
          <textarea
            id="content"
            bind:value={content}
            placeholder="Describe your goal or task in detail"
            rows="3"
            class="w-full px-3 py-2 bg-white dark:bg-gray-700 border border-gray-300 dark:border-gray-600 rounded-lg focus:outline-none focus:ring-2 focus:ring-cyan-500 text-gray-900 dark:text-white placeholder:text-gray-500 dark:placeholder:text-gray-400 resize-none"
            class:border-red-500={errors.content}
          ></textarea>
        {:else}
          <input
            id="content"
            type="url"
            bind:value={content}
            placeholder="https://example.com/resource"
            class="w-full px-3 py-2 bg-white dark:bg-gray-700 border border-gray-300 dark:border-gray-600 rounded-lg focus:outline-none focus:ring-2 focus:ring-cyan-500 text-gray-900 dark:text-white placeholder:text-gray-500 dark:placeholder:text-gray-400"
            class:border-red-500={errors.content}
          />
        {/if}
        {#if errors.content}
          <p class="text-red-500 text-sm mt-1">{errors.content}</p>
        {/if}
      </div>
      
      <!-- Modal Actions -->
      <div class="flex gap-3 pt-4">
        <button
          type="button"
          onclick={onClose}
          class="flex-1 px-4 py-2 border border-gray-300 dark:border-gray-600 rounded-lg hover:bg-gray-50 dark:hover:bg-gray-700 transition-colors text-gray-700 dark:text-gray-300"
          aria-label="Cancel"
        >
          Cancel
        </button>
        <button
          type="submit"
          class="flex-1 px-4 py-2 bg-cyan-500 hover:bg-cyan-600 text-white rounded-lg transition-colors font-medium"
          aria-label="Add Task"
        >
          Add Task
        </button>
      </div>
    </form>
  </div>
</div>
