<script lang="ts">
  import '../app.css';
  import ThemeSelector from '$lib/components/ThemeSelector.svelte';
  interface Props {
    children?: import('svelte').Snippet;
  }

  let { children }: Props = $props();
</script>

<div class="min-h-screen bg-background">
  <header class="border-b border-border bg-card">
    <div class="container mx-auto px-4 py-4 flex items-center justify-between">
      <div class="flex items-center gap-3">
        <div class="w-8 h-8 bg-primary rounded-lg flex items-center justify-center">
          <svg class="w-5 h-5 text-primary-foreground" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z" />
          </svg>
        </div>
        <h1 class="text-xl font-heading font-bold text-foreground">Progress Tracker</h1>
      </div>
      
      <!-- replaced simple theme toggle with enhanced theme selector -->
      <ThemeSelector />
    </div>
  </header>
  
  <main class="container mx-auto px-4 py-8">
    {@render children?.()}
  </main>
</div>
