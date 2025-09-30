<template>
  <div
    class="flex items-center gap-3"
    aria-label="CATEPIE Logo"
  >
    <div class="bg-primary p-2 rounded-lg">
      <UIcon
        name="i-lucide-hammer"
        class="text-white"
        :size="20"
      />
    </div>
    <div class="min-w-0">
      <h1 class="text-xl font-bold text-primary truncate">
        CATEPIE
      </h1>
      <p class="text-xs text-muted hidden sm:block">
        24-Hour Contractor Matching
      </p>
    </div>
  </div>
</template>
