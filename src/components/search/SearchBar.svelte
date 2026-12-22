
<script lang="ts">
    import { onMount, tick } from 'svelte';

    let isCompact = $state(false);
    let isSearchOpen = $state(false);

    let searchInput: HTMLInputElement;
    let searchTrigger: HTMLButtonElement;

    const SCROLL_THRESHOLD = 100;

    function handleScroll() {
        isCompact = window.scrollY > SCROLL_THRESHOLD;
    }

    async function openSearch() {
        isSearchOpen = true;
        await tick();
        searchInput?.focus();
    }

    function closeSearch() {
        isSearchOpen = false;
        searchTrigger?.focus();
    }

    function handleKeydown(event: KeyboardEvent) {
        const isShortcut =
            (event.ctrlKey || event.metaKey) &&
            event.key.toLowerCase() === 'k';

        if (isShortcut) {
            event.preventDefault();
            if (!isSearchOpen) openSearch();
            return;
        }

        if (event.key === 'Escape' && isSearchOpen) {
            closeSearch();
        }
    }

    onMount(() => {
        window.addEventListener('scroll', handleScroll, { passive: true });
        window.addEventListener('keydown', handleKeydown);

        handleScroll();

        return () => {
            window.removeEventListener('scroll', handleScroll);
            window.removeEventListener('keydown', handleKeydown);
        };
    });
</script>

<svelte:window />

<div class:compact={isCompact} class="search-container">
    <button
            bind:this={searchTrigger}
            class="search-trigger"
            aria-label="Open documentation search"
            aria-haspopup="dialog"
            aria-expanded={isSearchOpen}
            onclick={openSearch}
    >
        {#if isCompact}
            <svg
                    class="notch-shape"
                    viewBox="0 0 320 38"
                    preserveAspectRatio="none"
                    aria-hidden="true"
            >
                <path
                        d="
            M0 0
            H320
            C300 0 291 5 272 18
            C251 32 239 34 210 34
            H110
            C81 34 69 32 48 18
            C29 5 20 0 0 0
            Z
          "
                />
            </svg>

            <span class="compact-shortcut">
        <kbd>CTRL</kbd>
        <span>+</span>
        <kbd>K</kbd>
      </span>
        {:else}
      <span class="search-icon" aria-hidden="true">
        <svg viewBox="0 0 24 24" fill="none">
          <circle cx="10.8" cy="10.8" r="6.8" />
          <path d="m16 16 4 4" />
        </svg>
      </span>

            <span class="search-placeholder">
        Search documentation...
      </span>

            <kbd class="expanded-shortcut">CTRL K</kbd>
        {/if}
    </button>
</div>

{#if isSearchOpen}
    <div
            class="search-overlay"
            role="presentation"
            onclick={(event) => {
      if (event.target === event.currentTarget) closeSearch();
    }}
    >
        <section
                class="search-dialog"
                role="dialog"
                aria-modal="true"
                aria-label="Search documentation"
        >
            <div class="dialog-search">
        <span class="search-icon" aria-hidden="true">
          <svg viewBox="0 0 24 24" fill="none">
            <circle cx="10.8" cy="10.8" r="6.8" />
            <path d="m16 16 4 4" />
          </svg>
        </span>

                <input
                        bind:this={searchInput}
                        type="search"
                        placeholder="Search documentation..."
                        autocomplete="off"
                        spellcheck="false"
                        aria-label="Search documentation"
                />

                <kbd>ESC</kbd>
            </div>

            <div class="search-results">
                <p>Start typing to search your documentation.</p>
            </div>

            <footer class="dialog-footer">
                <span><kbd>↑</kbd> <kbd>↓</kbd> to navigate</span>
                <span><kbd>ENTER</kbd> to select</span>
                <span><kbd>ESC</kbd> to close</span>
            </footer>
        </section>
    </div>
{/if}

<style>
    .search-container {
        position: fixed;
        z-index: 100;
        top: 24px;
        left: 50%;
        width: min(620px, calc(100vw - 40px));
        height: 46px;
        transform: translateX(-50%);
        transition:
                width 350ms cubic-bezier(.2, .8, .2, 1),
                height 350ms cubic-bezier(.2, .8, .2, 1),
                top 350ms cubic-bezier(.2, .8, .2, 1);
    }

    .search-trigger {
        position: relative;
        display: flex;
        align-items: center;
        width: 100%;
        height: 100%;
        gap: 12px;
        padding: 0 16px;
        overflow: hidden;

        color: var(--color-text-secondary);
        background: var(--color-surface);
        border: 1px solid var(--color-border);
        border-radius: var(--radius-md);
        box-shadow: var(--shadow-search);

        font: inherit;
        text-align: left;
        cursor: pointer;

        transition:
                background 200ms ease,
                border-color 200ms ease,
                border-radius 350ms ease,
                box-shadow 200ms ease;
    }

    .search-trigger:hover {
        background: var(--color-surface-hover);
        border-color: var(--color-border-strong);
    }

    .search-icon {
        display: flex;
        flex-shrink: 0;
        width: 19px;
        height: 19px;
    }

    .search-icon svg {
        width: 100%;
        height: 100%;
        stroke: currentColor;
        stroke-width: 1.7;
        stroke-linecap: round;
    }

    .search-placeholder {
        flex: 1;
        color: var(--color-text-muted);
        font-size: 14px;
    }

    kbd {
        display: inline-flex;
        align-items: center;
        justify-content: center;
        padding: 3px 6px;

        color: var(--color-text-muted);
        background: var(--color-surface-hover);
        border: 1px solid var(--color-border);
        border-radius: var(--radius-sm);

        font-family: var(--font-code);
        font-size: 10px;
        line-height: 1.4;
    }

    /* Compact notch */

    .search-container.compact {
        top: 0;
        width: min(220px, 60vw);
        height: 38px;
    }

    .compact .search-trigger {
        position: relative;
        display: flex;
        justify-content: center;
        align-items: flex-start;
        overflow: visible;
        padding: 0;
        background: transparent;
        border: 0;
        border-radius: 0;
        box-shadow: none;
    }

    .compact .search-trigger:hover {
        background: transparent;
    }

    .notch-shape {
        position: absolute;
        inset: 0;
        width: 100%;
        height: 38px;
        overflow: visible;
        filter: drop-shadow(0 4px 5px rgb(0 0 0 / 8%));
        pointer-events: none;
    }

    .notch-shape path {
        fill: var(--color-surface);
        stroke: var(--color-border);
        stroke-width: 1;
        vector-effect: non-scaling-stroke;
    }

    .compact-shortcut {
        position: relative;
        z-index: 1;
        display: flex;
        align-items: center;
        gap: 4px;
        padding-top: 7px;

        color: var(--color-text-muted);
        font-family: var(--font-code);
        font-size: 10px;
    }

    .compact-shortcut kbd {
        padding: 2px 4px;
        background: transparent;
        border: 0;
    }

    /* Search dialog */

    .search-overlay {
        position: fixed;
        z-index: 200;
        inset: 0;
        display: flex;
        justify-content: center;
        align-items: flex-start;
        padding: 15vh 20px 20px;

        background: rgb(0 0 0 / 35%);
        backdrop-filter: blur(4px);
        animation: fade-in 150ms ease;
    }

    .search-dialog {
        width: min(600px, 100%);
        overflow: hidden;

        background: var(--color-surface);
        border: 1px solid var(--color-border);
        border-radius: var(--radius-dialog);
        box-shadow: var(--shadow-dialog);

        animation: dialog-in 180ms ease;
    }

    .dialog-search {
        display: flex;
        align-items: center;
        gap: 12px;
        padding: 18px;

        border-bottom: 1px solid var(--color-border);
        color: var(--color-text-secondary);
    }

    .dialog-search input {
        flex: 1;
        min-width: 0;
        padding: 0;

        color: var(--color-text);
        background: transparent;
        border: 0;
        outline: none;

        font: inherit;
        font-size: 15px;
    }

    .dialog-search input::placeholder {
        color: var(--color-text-muted);
    }

    .search-results {
        min-height: 160px;
        padding: 24px 18px;

        color: var(--color-text-muted);
        font-size: 13px;
    }

    .search-results p {
        margin: 0;
    }

    .dialog-footer {
        display: flex;
        flex-wrap: wrap;
        gap: 16px;
        padding: 12px 18px;

        color: var(--color-text-muted);
        background: var(--color-bg);
        border-top: 1px solid var(--color-border);

        font-size: 11px;
    }

    .dialog-footer span {
        display: flex;
        align-items: center;
        gap: 4px;
    }

    @keyframes fade-in {
        from { opacity: 0; }
        to { opacity: 1; }
    }

    @keyframes dialog-in {
        from {
            opacity: 0;
            transform: translateY(-8px);
        }
        to {
            opacity: 1;
            transform: translateY(0);
        }
    }

    @media (max-width: 480px) {
        .search-container {
            top: 16px;
        }

        .dialog-footer {
            gap: 8px;
        }
    }

    @media (prefers-reduced-motion: reduce) {
        .search-container,
        .search-trigger,
        .search-dialog {
            transition: none;
            animation: none;
        }
    }
</style>
