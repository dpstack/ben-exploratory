<script>
  import aliens from '../aliens.json'
  let query = ''
  let selected = null
  $: filtered = aliens.filter(a => a.name.toLowerCase().includes(query.toLowerCase()))

  function open(item){ selected = item }
  function close(){ selected = null }

  function handleKeydown(e){
    if(e.key === 'Escape') close()
  }
</script>

<svelte:window on:keydown={handleKeydown} />

<main class="min-h-screen bg-slate-50 p-6">
  <header class="max-w-5xl mx-auto">
    <h1 class="text-4xl font-extrabold text-slate-900 mb-2">Ben10 — Galería</h1>
    <p class="text-slate-600 mb-4">Explora las criaturas: busca, filtra y abre detalles.</p>
    <div class="flex gap-3">
      <input bind:value={query} placeholder="Buscar por nombre..." class="flex-1 px-4 py-2 rounded-md border shadow-sm"/>
      <button class="px-4 py-2 bg-indigo-600 text-white rounded-md">Buscar</button>
    </div>
  </header>

  <section class="max-w-5xl mx-auto mt-8">
    <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-6">
      {#each filtered as alien}
        <button
          type="button"
          class="text-left bg-white rounded-xl shadow hover:shadow-lg transition p-4 cursor-pointer"
          on:click={() => open(alien)}
          on:keydown={(e) => { if (e.key === 'Enter' || e.key === ' ') open(alien) }}
        >
          <div class="h-40 bg-slate-100 rounded-md mb-3 flex items-center justify-center overflow-hidden">
            {#if alien.image_url}
              <img src={alien.image_url} alt={alien.name} class="object-contain h-full" loading="lazy" />
            {:else}
              <div class="text-slate-400">Sin imagen</div>
            {/if}
          </div>
          <h2 class="text-lg font-semibold">{alien.name}</h2>
          <p class="text-sm text-slate-500">{alien.type ?? 'Desconocido'}</p>
          <div class="mt-3">
            {#if alien.url}
              <a href={alien.url} target="_blank" rel="noopener noreferrer" class="text-indigo-600 hover:underline text-sm">Ver ficha</a>
            {/if}
          </div>
        </button>
      {/each}
    </div>
  </section>

  {#if selected}
    <div class="fixed inset-0 flex items-center justify-center">
      <button type="button" class="absolute inset-0 bg-black/50" aria-label="Cerrar modal" on:click={close}></button>
      <div class="bg-white rounded-xl p-6 max-w-md w-full z-10" on:click|stopPropagation role="dialog" aria-modal="true">
        <div class="flex justify-between items-start">
          <h3 class="text-2xl font-bold">{selected.name}</h3>
          <button class="text-slate-500" on:click={close}>✕</button>
        </div>
        {#if selected.image_url}
          <div class="mt-4 bg-slate-50 rounded-md overflow-hidden flex items-center justify-center h-48">
            <img src={selected.image_url} alt={selected.name} class="object-contain h-full" loading="lazy" />
          </div>
        {/if}
        <div class="mt-4">
          <p class="text-slate-600">{selected.description ?? 'Sin descripción disponible.'}</p>
        </div>
        <div class="mt-4 flex gap-2">
          <span class="px-3 py-1 bg-slate-100 rounded-full text-sm">Tipo: {selected.type ?? '—'}</span>
        </div>
        <div class="mt-4 flex gap-2">
          {#if selected.url}
            <a href={selected.url} target="_blank" rel="noopener noreferrer" class="px-3 py-2 bg-indigo-600 text-white rounded-md">Abrir ficha</a>
          {/if}
          <button type="button" class="px-3 py-2 border rounded-md" on:click={close}>Cerrar</button>
        </div>
      </div>
    </div>
  {/if}
</main>
