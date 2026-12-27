<svelte:options runes={true} />

<script>
  // Pop-up update PWA — bentuk KARTU (ikon, judul, tombol Update).
  //
  // Aturan owner (27 Des 2026), sama di semua aplikasi PWA-nya:
  //   1. Pop-up muncul sendiri begitu ada versi baru; aplikasi TIDAK pernah muat
  //      ulang sendiri di tengah kerjaan.
  //   2. Sekali tap "Update" -> muat ulang ke versi terbaru (bukan lewat App
  //      Store / Play Store).
  //   3. Sesudah kemuat ulang muncul tanda singkat "Udah versi terbaru".
  //   4. Bentuk & cara kerja sama di semua aplikasi; yang beda cuma warnanya.
  //
  // Versi baru ketahuan dari SvelteKit yang polling _app/version.json tiap 60 dtk
  // (lihat svelte.config.js), plus dicek tiap aplikasi balik ke depan.
  import { onMount } from 'svelte';
  import { updated } from '$app/stores';
  import { beforeNavigate } from '$app/navigation';

  const KUNCI_SELESAI = 'kas_update_selesai';
  let sibuk = $state(false);
  let selesai = $state(false);

  // Update pending + user pindah halaman -> jadikan full reload biar langsung fresh.
  beforeNavigate(({ willUnload, to }) => {
    if ($updated && !willUnload && to?.url) {
      location.href = to.url.href;
    }
  });

  onMount(() => {
    // Baru aja muat ulang karena tombol Update? Kasih tanda singkat.
    let timer;
    try {
      if (sessionStorage.getItem(KUNCI_SELESAI) === '1') {
        sessionStorage.removeItem(KUNCI_SELESAI);
        selesai = true;
        timer = setTimeout(() => (selesai = false), 3500);
      }
    } catch {
      /* sessionStorage diblok: lewatin aja */
    }
    // PWA di iOS nggak muat ulang sendiri pas dibuka lagi dari latar — cek manual.
    const onVisible = () => {
      if (document.visibilityState === 'visible') updated.check();
    };
    document.addEventListener('visibilitychange', onVisible);
    return () => {
      clearTimeout(timer);
      document.removeEventListener('visibilitychange', onVisible);
    };
  });

  function update() {
    if (sibuk) return;
    sibuk = true;
    try {
      sessionStorage.setItem(KUNCI_SELESAI, '1');
    } catch {
      /* lewatin */
    }
    // Jeda pendek biar tulisan "Memperbarui…" sempat tampil.
    setTimeout(() => location.reload(), 400);
  }
</script>

{#if $updated}
  <div class="upd" role="status" aria-live="polite">
    <div class="upd-box" class:sibuk>
      <span class="upd-ico" aria-hidden="true">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"
             stroke-linecap="round" stroke-linejoin="round">
          <path d="M3 12a9 9 0 0 1 15-6.7L21 8" />
          <path d="M21 3v5h-5" />
          <path d="M21 12a9 9 0 0 1-15 6.7L3 16" />
          <path d="M3 21v-5h5" />
        </svg>
      </span>
      <span class="upd-txt">
        <strong>Versi baru tersedia</strong>
        <small>Tap sekali, langsung terbaru</small>
      </span>
      <button type="button" class="upd-btn" onclick={update} disabled={sibuk}>
        {#if sibuk}<span class="upd-spin" aria-hidden="true"></span>Memperbarui…{:else}Update{/if}
      </button>
    </div>
  </div>
{:else if selesai}
  <div class="upd" role="status" aria-live="polite">
    <div class="upd-done">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.6"
           stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
        <path d="M20 6 9 17l-5-5" />
      </svg>
      Udah versi terbaru
    </div>
  </div>
{/if}

<style>
  .upd {
    position: fixed;
    left: 0;
    right: 0;
    /* nangkring di atas floating bottom-nav */
    bottom: calc(env(safe-area-inset-bottom, 0px) + 5.25rem);
    z-index: 40;
    display: flex;
    justify-content: center;
    padding: 0 12px;
    pointer-events: none;
  }

  .upd-box {
    pointer-events: auto;
    display: flex;
    align-items: center;
    gap: 12px;
    width: 100%;
    max-width: 420px;
    padding: 10px 10px 10px 12px;
    border-radius: 18px;
    color: var(--text);
    background: var(--surface-2);
    border: 1px solid var(--primary);
    box-shadow: 0 14px 34px rgba(0, 0, 0, 0.32);
    animation: upd-in 0.5s cubic-bezier(0.16, 1, 0.3, 1) both;
  }
  @supports (border-color: color-mix(in srgb, red 50%, blue)) {
    .upd-box {
      border-color: color-mix(in srgb, var(--primary) 50%, var(--border-strong));
    }
  }

  .upd-ico {
    flex: none;
    display: grid;
    place-items: center;
    width: 40px;
    height: 40px;
    border-radius: 12px;
    color: var(--primary-contrast);
    background: var(--grad-primary);
  }
  .upd-ico svg {
    width: 22px;
    height: 22px;
  }
  .upd-box.sibuk .upd-ico svg {
    animation: upd-spin 1s linear infinite;
  }

  .upd-txt {
    flex: 1;
    min-width: 0;
    display: flex;
    flex-direction: column;
    gap: 2px;
    line-height: 1.2;
    text-align: left;
  }
  .upd-txt strong {
    font-size: 15px;
    font-weight: 700;
  }
  .upd-txt small {
    font-size: 12.5px;
    color: var(--text-muted);
  }

  .upd-btn {
    flex: none;
    height: 40px;
    padding: 0 18px;
    border: 0;
    border-radius: 999px;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 8px;
    white-space: nowrap;
    font-family: inherit;
    font-size: 14px;
    font-weight: 700;
    line-height: 1;
    color: var(--primary-contrast);
    background: var(--grad-primary);
    cursor: pointer;
  }
  .upd-btn:active:not(:disabled) {
    transform: scale(0.97);
  }
  .upd-btn:focus-visible {
    outline: 2px solid var(--text);
    outline-offset: 2px;
  }
  .upd-btn:disabled {
    opacity: 0.9;
    cursor: wait;
  }
  .upd-spin {
    width: 14px;
    height: 14px;
    border-radius: 50%;
    border: 2px solid currentColor;
    border-right-color: transparent;
    animation: upd-spin 0.7s linear infinite;
  }

  .upd-done {
    pointer-events: auto;
    display: inline-flex;
    align-items: center;
    gap: 8px;
    height: 40px;
    padding: 0 16px 0 12px;
    border-radius: 999px;
    font-size: 14px;
    font-weight: 600;
    color: var(--text);
    background: var(--surface-2);
    border: 1px solid var(--border-strong);
    box-shadow: 0 10px 26px rgba(0, 0, 0, 0.28);
    animation: upd-in 0.4s cubic-bezier(0.16, 1, 0.3, 1) both;
  }
  .upd-done svg {
    width: 18px;
    height: 18px;
    color: var(--primary);
  }

  /* layar lebar: Fold kebuka, tablet, PC */
  @media (min-width: 600px) {
    .upd {
      justify-content: flex-end;
      padding: 0 20px;
    }
  }
  @media (max-width: 359px) {
    .upd-txt small {
      display: none;
    }
  }

  @keyframes upd-in {
    from { opacity: 0; transform: translateY(60%); }
    to   { opacity: 1; transform: none; }
  }
  @keyframes upd-spin {
    to { transform: rotate(360deg); }
  }

  @media (prefers-reduced-motion: reduce) {
    .upd-box, .upd-done { animation: none; }
    .upd-box.sibuk .upd-ico svg { animation: none; }
  }
</style>
