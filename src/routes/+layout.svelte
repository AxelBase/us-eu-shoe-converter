<script lang="ts">
  import "../app.css";
  import { base } from '$app/paths';
  import { fly, fade } from 'svelte/transition';

  const currentYear = new Date().getFullYear();
  let isDropdownOpen = false;

  function toggleDropdown() { isDropdownOpen = !isDropdownOpen; }
  function closeDropdown() { isDropdownOpen = false; }

  function clickOutside(node: HTMLElement) {
    const handleClick = (event: MouseEvent) => {
      if (node && !node.contains(event.target as Node)) {
        node.dispatchEvent(new CustomEvent('click_outside'));
      }
    };
    document.addEventListener('click', handleClick, true);
    return {
      destroy() { document.removeEventListener('click', handleClick, true); }
    };
  }
</script>

<header class="custom-navbar sticky-top">
  <nav class="container d-flex justify-content-between align-items-center py-2">
    <div class="d-flex align-items-center gap-3">
      <a href="{base}/" class="d-flex align-items-center text-decoration-none brand-group">
        <img src="{base}/AxelLab-Logo.ico" alt="Logo" class="brand-logo" />
        <span class="brand-name">AxelBase</span>
      </a>

      <div class="position-relative" use:clickOutside on:click_outside={closeDropdown}>
        <button 
          class="bmac-button"
          on:click={toggleDropdown}
          aria-label="Support options"
        >
          <span class="d-none d-sm-inline">Buy me a Coffee</span>
        </button>

        {#if isDropdownOpen}
          <div class="bmac-dropdown" transition:fly={{ y: -10, duration: 300 }}>
            <a href="https://buymeacoffee.com/axelbase" target="_blank" rel="noopener">
              <span class="amount">$3</span> <span>Small Roast</span>
            </a>
            <a href="https://buymeacoffee.com/axelbase" target="_blank" rel="noopener">
              <span class="amount">$5</span> <span>Medium Roast</span>
            </a>
            <a href="https://buymeacoffee.com/axelbase" target="_blank" rel="noopener">
              <span class="amount">$10</span> <span>Large Roast</span>
            </a>
            <a href="https://buymeacoffee.com/axelbase" target="_blank" rel="noopener" class="custom-link">
              Own Amount
            </a>
            <a href="bitcoin:bc1q3p0e6vt492m4w4fpz5m2cl4zcfuqqkgaj6myc9?label=AxelBase" class="crypto-link">
              Bitcoin Support
            </a>
          </div>
        {/if}
      </div>
    </div>

    <ul class="nav-links d-none d-lg-flex m-0 list-unstyled">
      <li><a href="{base}/">Home</a></li>
      <li><a href="{base}/#about">About</a></li>
      <li><a href="{base}/#how-to-use">How to use</a></li>
      <li><a href="{base}/#faq">FAQ</a></li>
      <li><a href="{base}/blog">Blog</a></li>
    </ul>
  </nav>
</header>

<main>
  <slot />
</main>

<footer class="fixed-bottom">
  <div class="container d-flex flex-column flex-md-row justify-content-between align-items-center">
    <p class="m-0">© {currentYear} AxelBase US to EU Shoe Size Converter</p>
    <div class="footer-links">
      <a href="{base}/privacy">Privacy</a>
      <a href="{base}/terms">Terms</a>
    </div>
  </div>
</footer>

<style>
  .custom-navbar {
    background: rgba(255, 255, 255, 0.9);
    backdrop-filter: blur(10px);
    border-bottom: 2px solid var(--brand-turquoise-light);
    z-index: 1050;
  }

  .brand-logo {
    height: 40px;
    transition: transform 0.3s ease;
  }

  .brand-group:hover .brand-logo {
    transform: rotate(15deg) scale(1.1);
  }

  .brand-name {
    font-weight: 700;
    font-size: 1.5rem;
    color: var(--brand-turquoise);
    margin-left: 10px;
  }

  .bmac-button {
    background: var(--brand-turquoise);
    color: white;
    border: none;
    padding: 8px 20px;
    border-radius: 50px;
    font-weight: 600;
    font-size: 0.9rem;
    display: flex;
    align-items: center;
    gap: 8px;
    transition: var(--transition-smooth);
  }

  .bmac-button:hover {
    background: var(--brand-turquoise-hover);
    transform: scale(1.05);
    box-shadow: 0 5px 15px rgba(63, 136, 143, 0.3);
  }

  .bmac-dropdown {
    position: absolute;
    top: 55px;
    left: 0;
    width: 220px;
    background: white;
    border-radius: 20px;
    box-shadow: 0 10px 40px rgba(0,0,0,0.1);
    overflow: hidden;
    border: 1px solid var(--brand-turquoise-light);
  }

  .bmac-dropdown a {
    display: flex;
    justify-content: space-between;
    padding: 12px 20px;
    text-decoration: none;
    color: var(--text-dark);
    font-size: 0.9rem;
    transition: background 0.2s;
  }

  .bmac-dropdown a:hover {
    background: var(--brand-turquoise-light);
    color: var(--brand-turquoise);
  }

  .amount {
    font-weight: 700;
    color: var(--brand-turquoise);
  }

  .custom-link { border-top: 1px solid #eee; font-weight: 600; }
  .crypto-link { font-size: 0.8rem !important; opacity: 0.8; }

  .nav-links { gap: 30px; }
  .nav-links a {
    text-decoration: none;
    color: var(--text-dark);
    font-weight: 600;
    position: relative;
    transition: color 0.3s;
  }

  .nav-links a:hover { color: var(--brand-turquoise); }
  .nav-links a::after {
    content: '';
    position: absolute;
    bottom: -5px;
    left: 0;
    width: 0;
    height: 2px;
    background: var(--brand-turquoise);
    transition: width 0.3s;
  }
  .nav-links a:hover::after { width: 100%; }

  footer {
    background: var(--brand-turquoise);
    color: white;
    padding: 15px 0;
    font-size: 0.85rem;
    position: relative;
  }

  .footer-links a {
    color: white;
    text-decoration: none;
    margin-left: 20px;
    opacity: 0.8;
  }

  .footer-links a:hover { opacity: 1; text-decoration: underline; }
</style>