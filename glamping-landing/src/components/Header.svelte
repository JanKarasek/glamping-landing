<script lang="ts">
export let title: string = 'Glamping v přírodě';
</script>

<header class="w-full bg-white/80 backdrop-blur border-b border-emerald-100 shadow-sm fixed top-0 left-0 z-50">
  <div class="max-w-6xl mx-auto flex items-center justify-between px-6 py-4">
    <a href="/" class="flex items-center gap-3 font-bold text-emerald-900 text-xl tracking-tight">
      <svg width="32" height="32" fill="none" viewBox="0 0 32 32"><circle cx="16" cy="16" r="16" fill="#059669"/><path d="M8 20l8-12 8 12H8z" fill="#fff"/></svg>
      {title}
    </a>
    <nav class="hidden md:flex gap-8 text-emerald-800 font-medium">
      <a href="#galerie" class="hover:text-emerald-600 transition">Galerie</a>
      <a href="#rezervace" class="hover:text-emerald-600 transition">Rezervace</a>
    </nav>
  </div>
</header>

<style>
header { box-shadow: 0 2px 12px 0 rgba(16, 185, 129, 0.04); }
</style>
