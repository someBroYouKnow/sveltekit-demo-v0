<script>
  import { onMount } from 'svelte';
  import { browser } from '$app/environment';
  
  let theme = $state('light');
  let showDropdown = $state(false);
  
  const themes = [
    {
      id: 'light',
      name: 'Light',
      icon: 'M12 3v1m0 16v1m9-9h-1M4 12H3m15.364 6.364l-.707-.707M6.343 6.343l-.707-.707m12.728 0l-.707.707M6.343 17.657l-.707.707M16 12a4 4 0 11-8 0 4 4 0 018 0z'
    },
    {
      id: 'dark',
      name: 'Dark',
      icon: 'M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z'
    },
    {
      id: 'system',
      name: 'System',
      icon: 'M9.75 17L9 20l-1 1h8l-1-1-.75-3M3 13h18M5 17h14a2 2 0 002-2V5a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z'
    }
  ];
  
  onMount(() => {
    // Load theme from localStorage
    const savedTheme = localStorage.getItem('theme') || 'system';
    theme = savedTheme;
    applyTheme(theme);
    
    console.log('[v0] Theme loaded:', savedTheme);
  });
  
  function applyTheme(newTheme) {
    if (!browser) return;
    
    let actualTheme = newTheme;
    
    if (newTheme === 'system') {
      actualTheme = window.matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light';
    }
    
    console.log('[v0] Applying theme:', newTheme, 'actual:', actualTheme);
    document.documentElement.setAttribute('data-theme', actualTheme);
    localStorage.setItem('theme', newTheme);
    
    // Force a repaint to ensure theme changes are applied
    document.documentElement.style.display = 'none';
    document.documentElement.offsetHeight; // Trigger reflow
    document.documentElement.style.display = '';
  }
  
  function selectTheme(newTheme) {
    theme = newTheme;
    applyTheme(newTheme);
    showDropdown = false;
  }
  
  function handleClickOutside(event) {
    if (!event.target.closest('.theme-selector')) {
      showDropdown = false;
    }
  }
  
  onMount(() => {
    if (browser) {
      document.addEventListener('click', handleClickOutside);
      
      // Listen for system theme changes
      const mediaQuery = window.matchMedia('(prefers-color-scheme: dark)');
      const handleSystemThemeChange = () => {
        if (theme === 'system') {
          applyTheme('system');
        }
      };
      
      mediaQuery.addEventListener('change', handleSystemThemeChange);
      
      return () => {
        document.removeEventListener('click', handleClickOutside);
        mediaQuery.removeEventListener('change', handleSystemThemeChange);
      };
    }
  });
  
  function getCurrentThemeIcon() {
    const currentTheme = themes.find(t => t.id === theme);
    return currentTheme?.icon || themes[0].icon;
  }
</script>

<div class="theme-selector relative">
  <button
    onclick={() => showDropdown = !showDropdown}
    class="p-2 rounded-lg bg-muted hover:bg-accent transition-colors flex items-center gap-2"
    aria-label="Select theme"
    aria-expanded={showDropdown}
  >
    <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d={getCurrentThemeIcon()} />
    </svg>
    <svg class="w-4 h-4 transition-transform" class:rotate-180={showDropdown} fill="none" stroke="currentColor" viewBox="0 0 24 24">
      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
    </svg>
  </button>
  
  {#if showDropdown}
    <!-- Using explicit colors instead of undefined CSS custom properties -->
    <div class="absolute right-0 top-full mt-2 w-48 bg-white dark:bg-gray-800 border border-gray-200 dark:border-gray-700 rounded-lg shadow-lg z-50">
      <div class="p-2">
        <div class="text-sm font-medium text-gray-900 dark:text-gray-100 px-2 py-1 mb-1">
          Choose Theme
        </div>
        {#each themes as themeOption}
          <button
            onclick={() => selectTheme(themeOption.id)}
            class="w-full flex items-center gap-3 px-3 py-2 text-sm rounded-lg hover:bg-gray-100 dark:hover:bg-gray-700 transition-colors text-gray-700 dark:text-gray-300"
            class:bg-cyan-100={theme === themeOption.id}
            class:dark:bg-cyan-900={theme === themeOption.id}
            class:text-cyan-700={theme === themeOption.id}
            class:dark:text-cyan-300={theme === themeOption.id}
          >
            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d={themeOption.icon} />
            </svg>
            <span>{themeOption.name}</span>
            {#if theme === themeOption.id}
              <svg class="w-4 h-4 ml-auto text-cyan-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7" />
              </svg>
            {/if}
          </button>
        {/each}
      </div>
      
      <div class="border-t border-gray-200 dark:border-gray-700 p-2">
        <div class="text-xs text-gray-500 dark:text-gray-400 px-2 py-1">
          System theme follows your OS preference
        </div>
      </div>
    </div>
  {/if}
</div>

<style>
  .rotate-180 {
    transform: rotate(180deg);
  }
</style>
