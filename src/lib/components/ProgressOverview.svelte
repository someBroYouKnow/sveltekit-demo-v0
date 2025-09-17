<script>
  let { tasks } = $props();
  
  // Calculate overall statistics
  const stats = $derived.by(() => {
    if (tasks.length === 0) {
      return {
        totalTasks: 0,
        completedTasks: 0,
        averageProgress: 0,
        tasksInProgress: 0
      };
    }
    
    const totalTasks = tasks.length;
    const completedTasks = tasks.filter(task => task.progress === 100).length;
    const averageProgress = Math.round(
      tasks.reduce((sum, task) => sum + task.progress, 0) / totalTasks
    );
    const tasksInProgress = tasks.filter(task => task.progress > 0 && task.progress < 100).length;
    
    return {
      totalTasks,
      completedTasks,
      averageProgress,
      tasksInProgress
    };
  });
  
  // Get recent activity (tasks updated in last 7 days)
  const recentActivity = $derived.by(() => {
    const sevenDaysAgo = new Date();
    sevenDaysAgo.setDate(sevenDaysAgo.getDate() - 7);
    
    return tasks
      .filter(task => task.updatedAt > sevenDaysAgo)
      .sort((a, b) => b.updatedAt - a.updatedAt)
      .slice(0, 3);
  });
  
  function getProgressColor(progress) {
    if (progress >= 80) return 'text-green-600';
    if (progress >= 50) return 'text-yellow-600';
    if (progress >= 25) return 'text-orange-600';
    return 'text-red-600';
  }
  
  function getProgressBgColor(progress) {
    if (progress >= 80) return 'bg-green-500';
    if (progress >= 50) return 'bg-yellow-500';
    if (progress >= 25) return 'bg-orange-500';
    return 'bg-red-500';
  }
  
  function formatRelativeTime(date) {
    const now = new Date();
    const diffInHours = Math.floor((now - date) / (1000 * 60 * 60));
    
    if (diffInHours < 1) return 'Just now';
    if (diffInHours < 24) return `${diffInHours}h ago`;
    
    const diffInDays = Math.floor(diffInHours / 24);
    if (diffInDays < 7) return `${diffInDays}d ago`;
    
    return date.toLocaleDateString();
  }
</script>

<div class="grid gap-6 md:grid-cols-2 lg:grid-cols-4 mb-8">
  <!-- Total Tasks -->
  <div class="bg-card border border-border rounded-lg p-6">
    <div class="flex items-center justify-between">
      <div>
        <p class="text-sm font-medium text-muted-foreground">Total Tasks</p>
        <p class="text-2xl font-bold text-card-foreground">{stats.totalTasks}</p>
      </div>
      <div class="w-12 h-12 bg-primary/10 rounded-lg flex items-center justify-center">
        <svg class="w-6 h-6 text-primary" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z" />
        </svg>
      </div>
    </div>
  </div>
  
  <!-- Completed Tasks -->
  <div class="bg-card border border-border rounded-lg p-6">
    <div class="flex items-center justify-between">
      <div>
        <p class="text-sm font-medium text-muted-foreground">Completed</p>
        <p class="text-2xl font-bold text-card-foreground">{stats.completedTasks}</p>
      </div>
      <div class="w-12 h-12 bg-green-500/10 rounded-lg flex items-center justify-center">
        <svg class="w-6 h-6 text-green-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z" />
        </svg>
      </div>
    </div>
  </div>
  
  <!-- Average Progress -->
  <div class="bg-card border border-border rounded-lg p-6">
    <div class="flex items-center justify-between">
      <div>
        <p class="text-sm font-medium text-muted-foreground">Avg Progress</p>
        <p class="text-2xl font-bold text-card-foreground {getProgressColor(stats.averageProgress)}">
          {stats.averageProgress}%
        </p>
      </div>
      <div class="w-12 h-12 bg-accent/10 rounded-lg flex items-center justify-center">
        <svg class="w-6 h-6 text-accent" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 7h8m0 0v8m0-8l-8 8-4-4-6 6" />
        </svg>
      </div>
    </div>
  </div>
  
  <!-- In Progress -->
  <div class="bg-card border border-border rounded-lg p-6">
    <div class="flex items-center justify-between">
      <div>
        <p class="text-sm font-medium text-muted-foreground">In Progress</p>
        <p class="text-2xl font-bold text-card-foreground">{stats.tasksInProgress}</p>
      </div>
      <div class="w-12 h-12 bg-secondary/10 rounded-lg flex items-center justify-center">
        <svg class="w-6 h-6 text-secondary" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" />
        </svg>
      </div>
    </div>
  </div>
</div>

<!-- Overall Progress Visualization -->
{#if tasks.length > 0}
  <div class="bg-card border border-border rounded-lg p-6 mb-8">
    <h3 class="text-lg font-heading font-semibold text-card-foreground mb-4">Overall Progress</h3>
    
    <!-- Progress Ring -->
    <div class="flex items-center gap-8">
      <div class="relative w-24 h-24">
        <svg class="w-24 h-24 transform -rotate-90" viewBox="0 0 100 100">
          <!-- Background circle -->
          <circle
            cx="50"
            cy="50"
            r="40"
            stroke="rgb(var(--muted))"
            stroke-width="8"
            fill="none"
          />
          <!-- Progress circle -->
          <circle
            cx="50"
            cy="50"
            r="40"
            stroke="rgb(var(--primary))"
            stroke-width="8"
            fill="none"
            stroke-dasharray="251.2"
            stroke-dashoffset="{251.2 - (stats.averageProgress / 100) * 251.2}"
            stroke-linecap="round"
            class="transition-all duration-500"
          />
        </svg>
        <div class="absolute inset-0 flex items-center justify-center">
          <span class="text-xl font-bold text-card-foreground">{stats.averageProgress}%</span>
        </div>
      </div>
      
      <div class="flex-1">
        <div class="grid grid-cols-2 gap-4 text-sm">
          <div>
            <span class="text-muted-foreground">Completion Rate:</span>
            <span class="font-medium text-card-foreground ml-2">
              {stats.totalTasks > 0 ? Math.round((stats.completedTasks / stats.totalTasks) * 100) : 0}%
            </span>
          </div>
          <div>
            <span class="text-muted-foreground">Active Tasks:</span>
            <span class="font-medium text-card-foreground ml-2">{stats.tasksInProgress}</span>
          </div>
        </div>
        
        <!-- Progress breakdown -->
        <div class="mt-4">
          <div class="flex items-center gap-2 mb-2">
            <div class="w-3 h-3 bg-green-500 rounded-full"></div>
            <span class="text-sm text-muted-foreground">Completed ({stats.completedTasks})</span>
          </div>
          <div class="flex items-center gap-2 mb-2">
            <div class="w-3 h-3 bg-primary rounded-full"></div>
            <span class="text-sm text-muted-foreground">In Progress ({stats.tasksInProgress})</span>
          </div>
          <div class="flex items-center gap-2">
            <div class="w-3 h-3 bg-muted rounded-full"></div>
            <span class="text-sm text-muted-foreground">
              Not Started ({stats.totalTasks - stats.completedTasks - stats.tasksInProgress})
            </span>
          </div>
        </div>
      </div>
    </div>
  </div>
{/if}

<!-- Recent Activity -->
{#if recentActivity.length > 0}
  <div class="bg-card border border-border rounded-lg p-6">
    <h3 class="text-lg font-heading font-semibold text-card-foreground mb-4">Recent Activity</h3>
    
    <div class="space-y-3">
      {#each recentActivity as task}
        <div class="flex items-center gap-3 p-3 bg-muted/50 rounded-lg">
          <div class="w-2 h-2 {getProgressBgColor(task.progress)} rounded-full"></div>
          <div class="flex-1 min-w-0">
            <p class="font-medium text-card-foreground truncate">{task.title}</p>
            <p class="text-sm text-muted-foreground">
              Progress updated to {task.progress}% • {formatRelativeTime(task.updatedAt)}
            </p>
          </div>
          <div class="text-sm font-medium {getProgressColor(task.progress)}">
            {task.progress}%
          </div>
        </div>
      {/each}
    </div>
  </div>
{/if}
