<template>
  <div class="min-h-screen bg-background md:flex">
    <aside class="bg-sidebar px-4 py-3 md:w-64 md:shrink-0 md:py-5">
      <p class="inline-block text-2xl font-black tracking-widest bg-gradient-to-r from-violet-700 to-fuchsia-500 bg-clip-text text-transparent">
        TAILWIND
      </p>
    </aside>

    <main class="flex-1 p-3 md:p-5">
      <header class="flex items-center justify-between">
        <h1 class="text-lg font-semibold">My Catalogs</h1>
        <CreateButton />
      </header>

      <section class="grid gap-2 mt-6 md:grid-cols-2 lg:grid-cols-3">
        <div class="flex flex-col bg-white border border-gray-200 rounded-md p-4">
          <h2 class="text-xs font-medium">Create catalog</h2>
          <p class="text-xs text-gray-500 mt-3">Create new catalog to add products and generate content.</p>
          <CreateButton class="w-full mt-8" />
        </div>

        <CatalogCard
          title="Christmas 2024"
          :tags="['Sneakers', 'boots']"
          date="12.27.2024"
          :products="254"
        />

        <CatalogCard
          title="A very big title for a catalog with many thing"
          :tags="['Sneakers', 'boots', 'Belt', 'Socks']"
          :more="3"
          date="12.27.2024"
          :products="254"
        />
      </section>
    </main>
  </div>
</template>
