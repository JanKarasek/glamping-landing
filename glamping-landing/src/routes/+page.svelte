<script>
import Header from '../components/Header.svelte';
import Footer from '../components/Footer.svelte';
import PrimaryButton from '../components/PrimaryButton.svelte';
const mail = 'info@glamping.cz';
function rezervovat() {
  window.location.href = `mailto:${mail}`;
}
let showForm = false;
let price = '';
let submitted = false;
function submitForm() {
  submitted = true;
  // Zde lze přidat napojení na backend nebo email
  console.log('Zájemce by zaplatil:', price);
}
</script>

<Header />

<main class="min-h-screen bg-gradient-to-br from-emerald-100 via-white to-emerald-50 text-gray-900 flex flex-col">
  <!-- HERO -->
  <section class="relative flex flex-col items-center justify-center text-center py-32 px-4 overflow-hidden">
  <img src="https://images.unsplash.com/photo-1506744038136-46273834b3fb?auto=format&fit=crop&w=1200&q=80" alt="Glamping v přírodě" class="absolute inset-0 w-full h-full object-cover opacity-60 scale-105 blur-sm pointer-events-none select-none transition-all duration-1000" loading="eager" />
    <div class="relative z-10 max-w-2xl mx-auto">
      <h1 class="text-5xl md:text-6xl font-extrabold tracking-tight text-emerald-900 drop-shadow-lg animate-fadein">Glamping v srdci přírody</h1>
      <p class="mt-6 text-xl md:text-2xl text-emerald-800/90 font-medium animate-fadein delay-200">Zažijte luxus, klid a soukromí v designových stanech a srubech. Probuďte se s vůní lesa a zpěvem ptáků.</p>
      <div class="mt-10 flex flex-col sm:flex-row gap-4 justify-center animate-fadein delay-300">
        {#if !showForm}
          <PrimaryButton onClick={() => showForm = true} className="text-lg px-8 py-4 shadow-xl">Rezervovat pobyt</PrimaryButton>
        {:else}
          <form class="flex flex-col items-center gap-4 mt-6" on:submit|preventDefault={submitForm}>
            <label class="text-lg font-medium text-emerald-900" for="price-input-hero">Kolik byste byli ochotni zaplatit za noc?</label>
            <input id="price-input-hero" type="number" min="0" bind:value={price} placeholder="Např. 1200" class="px-4 py-2 rounded border border-emerald-200 focus:outline-none focus:ring-2 focus:ring-emerald-400 w-48 text-center" required />
            <PrimaryButton type="submit" className="text-lg px-8 py-3">Odeslat zájem</PrimaryButton>
            {#if submitted}
              <div class="text-emerald-700 font-semibold mt-2">Děkujeme za váš zájem!</div>
            {/if}
          </form>
        {/if}
        <a href="#galerie" class="inline-flex items-center px-8 py-4 rounded-full bg-white/90 text-emerald-900 font-semibold border border-emerald-200 hover:bg-emerald-50 shadow">Prohlédnout galerii</a>
      </div>
    </div>
    <div class="absolute bottom-0 left-0 right-0 h-32 bg-gradient-to-t from-white to-transparent pointer-events-none" />
  </section>

  <!-- FEATURES -->
  <section class="max-w-5xl mx-auto px-4 py-20 grid grid-cols-1 md:grid-cols-2 gap-12">
    <div class="flex flex-col gap-8 justify-center">
      <h2 class="text-3xl font-bold text-emerald-900">Glamping v Micmanicích?</h2>
      <p class="text-lg text-emerald-800">Zvažujeme otevření unikátního glampingu v srdci vinařské oblasti Micmanice – uprostřed polí, s výhledem na vinohrady a v okolí historických bunkrů. Chceme zjistit, jestli by o takový zážitek byl zájem právě tady.</p>
      <ul class="space-y-4 text-lg mt-6">
        <li class="flex items-center gap-3"><span class="text-2xl">�</span> Vinařská oblast, cyklostezky, klid</li>
        <li class="flex items-center gap-3"><span class="text-2xl">⛺</span> Stanování s komfortem hotelu</li>
        <li class="flex items-center gap-3"><span class="text-2xl">🌄</span> Výhledy do krajiny a západy slunce</li>
        <li class="flex items-center gap-3"><span class="text-2xl">�</span> Bunkry a historie v okolí</li>
        <li class="flex items-center gap-3"><span class="text-2xl">�</span> Večery u ohně pod hvězdami</li>
      </ul>
    </div>
    <div class="flex items-center justify-center">
  <img src="https://images.unsplash.com/photo-1464983953574-0892a716854b?auto=format&fit=crop&w=600&q=80" alt="Designový stan v přírodě" class="rounded-3xl shadow-2xl w-full max-w-md border-4 border-emerald-100 animate-fadein" loading="lazy" />
    </div>
  </section>

  <!-- GALLERY -->
  <section id="galerie" class="bg-white py-20">
    <h2 class="text-3xl font-bold text-emerald-900 text-center mb-10">Galerie</h2>
    <div class="max-w-5xl mx-auto grid grid-cols-2 md:grid-cols-4 gap-6 px-4">
  <img src="https://images.unsplash.com/photo-1500534314209-a25ddb2bd429?auto=format&fit=crop&w=400&q=80" alt="Interiér stanu" class="rounded-xl shadow-lg hover:scale-105 transition-transform duration-300" loading="lazy" />
  <img src="https://images.unsplash.com/photo-1465101046530-73398c7f28ca?auto=format&fit=crop&w=400&q=80" alt="Večer u ohně" class="rounded-xl shadow-lg hover:scale-105 transition-transform duration-300" loading="lazy" />
  <img src="https://images.unsplash.com/photo-1502082553048-f009c37129b9?auto=format&fit=crop&w=400&q=80" alt="Přírodní stezka" class="rounded-xl shadow-lg hover:scale-105 transition-transform duration-300" loading="lazy" />
  <img src="https://images.unsplash.com/photo-1468421870903-4df1664ac249?auto=format&fit=crop&w=400&q=80" alt="Výhled na hvězdy" class="rounded-xl shadow-lg hover:scale-105 transition-transform duration-300" loading="lazy" />
    </div>
  </section>


  <!-- CONTACT / RESERVATION -->
  <section id="rezervace" class="py-20 bg-gradient-to-r from-emerald-100 via-white to-emerald-50">
    <div class="max-w-2xl mx-auto px-4 text-center">
      <h2 class="text-3xl font-bold text-emerald-900 mb-4">Zajímalo by vás to?</h2>
      <p class="mb-8 text-lg text-emerald-800">Pokud byste chtěli zažít glamping v Micmanicích, dejte nám vědět! Klikněte na tlačítko níže a napište, kolik byste byli ochotni za takové ubytování zaplatit za noc. Čím víc zájemců, tím větší šance na realizaci.</p>
      <script>
        let showForm = false;
        let price = '';
        let submitted = false;
        function submitForm() {
          submitted = true;
          if (window.gtag) {
            window.gtag('event', 'glamping_interest', {
              event_category: 'lead',
              event_label: 'micmanice',
              value: price
            });
          } else if (window.dataLayer) {
            window.dataLayer.push({
              event: 'glamping_interest',
              category: 'lead',
              label: 'micmanice',
              value: price
            });
          }
          // fallback log
          console.log('Zájemce by zaplatil:', price);
        }
      </script>
      {#if !showForm}
        <PrimaryButton onClick={() => showForm = true} className="text-lg px-10 py-5 shadow-xl animate-bounce">Mám zájem o glamping v Micmanicích</PrimaryButton>
      {:else}
        <form class="flex flex-col items-center gap-4 mt-6" on:submit|preventDefault={submitForm}>
          <label class="text-lg font-medium text-emerald-900" for="price-input">Kolik byste byli ochotni zaplatit za noc?</label>
          <input id="price-input" type="number" min="0" bind:value={price} placeholder="Např. 1200" class="px-4 py-2 rounded border border-emerald-200 focus:outline-none focus:ring-2 focus:ring-emerald-400 w-48 text-center" required />
          <PrimaryButton type="submit" className="text-lg px-8 py-3">Odeslat zájem</PrimaryButton>
          {#if submitted}
            <div class="text-emerald-700 font-semibold mt-2">Děkujeme za váš zájem!</div>
          {/if}
        </form>
      {/if}
    </div>
  </section>
</main>

<Footer />

<style>
@keyframes fadein {
  from { opacity: 0; transform: translateY(30px); }
  to { opacity: 1; transform: none; }
}
.animate-fadein {
  animation: fadein 1s cubic-bezier(.4,0,.2,1) both;
}
.delay-200 { animation-delay: 0.2s; }
.delay-300 { animation-delay: 0.3s; }
</style>
