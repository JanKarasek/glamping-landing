<script lang="ts">
export let onClick: () => void = () => {};
export let className = '';
export let type: 'button' | 'submit' = 'button';
export let showEmailDialog: boolean = false;
export let emailSubmitted: boolean = false;
export let email: string = '';
export let emailError: string = '';
</script>

<button
  class={`bg-emerald-600 hover:bg-emerald-700 text-white font-semibold rounded-full px-8 py-4 shadow-lg transition-all duration-200 focus:outline-none focus:ring-2 focus:ring-emerald-400 focus:ring-offset-2 active:scale-95 ${className}`}
  on:click={onClick}
  type={type}
>
  <slot />
</button>

{#if showEmailDialog}
  <div class="fixed inset-0 z-50 flex items-center justify-center bg-black/40">
    <div class="bg-white rounded-2xl shadow-2xl p-8 max-w-md w-full relative animate-fadein">
      {#if !emailSubmitted}
        <button class="absolute top-3 right-3 text-emerald-700 text-2xl" aria-label="Zavřít" on:click={() => showEmailDialog = false}>&times;</button>
        <h3 class="text-2xl font-bold text-emerald-900 mb-2 text-center">Získejte 20% slevu</h3>
        <p class="mb-4 text-emerald-800 text-center">Až projekt spustíme, pošleme vám na e-mail slevový poukaz na první pobyt.</p>
        <form class="flex flex-col gap-4" on:submit|preventDefault={submitEmail}>
          <input type="email" bind:value={email} placeholder="Váš e-mail" class="px-4 py-2 rounded border border-emerald-200 focus:outline-none focus:ring-2 focus:ring-emerald-400" required />
          {#if emailError}
            <div class="text-red-600 text-sm">{emailError}</div>
          {/if}
          <PrimaryButton type="submit" className="text-lg px-8 py-3">Chci slevu 20 %</PrimaryButton>
        </form>
      {:else}
        <div class="text-center py-8">
          <h3 class="text-2xl font-bold text-emerald-900 mb-2">Děkujeme!</h3>
          <p class="text-emerald-800">Jakmile projekt spustíme, pošleme vám slevový kód na e-mail.</p>
          <PrimaryButton onClick={() => showEmailDialog = false} className="mt-6">Zavřít</PrimaryButton>
        </div>
      {/if}
    </div>
  </div>
{/if}
