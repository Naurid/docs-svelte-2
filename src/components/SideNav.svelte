
<script lang="ts">

    let isCollapsed = $state(false);
    let isMobileOpen = $state(false);

    function toggleSidebar() {
        isCollapsed = !isCollapsed;
    }

    function closeMobileSidebar() {
        isMobileOpen = false;
    }
</script>

<div
        class="app-shell"
        class:collapsed={isCollapsed}
        class:mobile-open={isMobileOpen}
>
    <!-- Mobile backdrop -->
    {#if isMobileOpen}
        <button
                class="mobile-backdrop"
                aria-label="Close sidebar"
                onclick={closeMobileSidebar}
        ></button>
    {/if}

    <!-- Sidebar -->
    <aside class="sidebar">
        <!-- Header -->
        <div class="sidebar-header">
            <a href="" class="brand" aria-label="Home">
                <span class="brand-icon">D</span>
                <span class="brand-name">Docs</span>
            </a>

            <button
                    class="icon-button collapse-button"
                    onclick={toggleSidebar}
                    aria-label={isCollapsed ? 'Expand sidebar' : 'Collapse sidebar'}
                    title={isCollapsed ? 'Expand sidebar' : 'Collapse sidebar'}
            >
                <svg viewBox="0 0 24 24" fill="none">
                    <rect x="3" y="4" width="18" height="16" rx="2" />
                    <path d="M9 4v16" />
                </svg>
            </button>

            <button
                    class="icon-button mobile-close"
                    onclick={closeMobileSidebar}
                    aria-label="Close sidebar"
            >
                <svg viewBox="0 0 24 24" fill="none">
                    <path d="m18 6-12 12M6 6l12 12" />
                </svg>
            </button>
        </div>

        <div class="nav-section">
            <div class="section-label">Frontend</div>
            <a href="" class="nav-item" title="Svelte">
                <svg viewBox="0 0 24 24" fill="none">
                    <path
                            d="M18.8 5.2C16.2 2.8 11.6 2.5 8.5 4.5L5.2 6.7C2.8 8.3 2.5 11.5 4.5 13.7L5.2 14.5C4.3 16.4 4.8 18.7 6.5 20.1C9.1 22.2 13.4 21.9 16.3 20L19 18.1C21.3 16.5 21.6 13.4 19.7 11.3L19 10.5C19.8 8.6 19.7 6.7 18.8 5.2Z"
                    />
                    <path
                            d="m8 9.5 3.2-2.1c1.4-.9 3.2-.8 4.4.3M16 14.5l-3.2 2.1c-1.4.9-3.2.8-4.4-.3"
                    />
                </svg>
                <span>Svelte</span>
            </a>

            <a href="" class="nav-item" title="React">
                <svg viewBox="0 0 24 24" fill="none">
                    <circle cx="12" cy="12" r="1.5" />
                    <ellipse cx="12" cy="12" rx="10" ry="4" />
                    <ellipse cx="12" cy="12" rx="10" ry="4" transform="rotate(60 12 12)" />
                    <ellipse cx="12" cy="12" rx="10" ry="4" transform="rotate(120 12 12)" />
                </svg>
                <span>React</span>
            </a>

            <a href="" class="nav-item" title="Angular">
                <svg viewBox="0 0 24 24" fill="none">
                    <path d="M12 2.5 21 5.8 19.6 18.2 12 22 4.4 18.2 3 5.8 12 2.5Z" />
                    <path d="m7.5 16.5 4.5-10 4.5 10M9.2 13h5.6" />
                </svg>
                <span>Angular</span>
            </a>

            <a href="" class="nav-item" title="Blazor">
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 512 512" width="512" height="512"><path fill="currentColor" fill-rule="evenodd" d="M446.614 63.538c.394.229.724.553.96.942a191.63 191.63 0 0 1 18.809 122.187v.018C447.335 306.086 344.749 394.212 223.841 395.04a179.7 179.7 0 0 1-35.45-2.133c-50.49-8.576-88.136-51.25-90.346-102.418c.22-57.814 46.933-104.68 104.746-105.09c57.813-.408 105.185 45.792 106.223 103.597c.444 17.476-7.129 32.818-22.702 33.262c-16.64 0-24.427-11.875-24.427-27.858v-44.444c.02-14.97-12.053-27.146-27.022-27.253H197.6c-29.854-.197-55.984 20.012-63.302 48.955s6.069 59.143 32.428 73.159c26.36 14.015 58.882 8.226 78.785-14.025l1.298-1.956l1.315 2.151a45.87 45.87 0 0 0 39.111 18.631c27.988-2.032 49.249-26.014 47.911-54.044a140.7 140.7 0 0 0-3.857-34.365c-14.271-65.86-75.98-110.306-142.969-102.97c-66.988 7.334-117.618 64.08-117.298 131.468c.857 71.68 58.258 129.843 129.92 131.645c0 0 7.17.653 16.138.671h.82c1.237-.003 2.504-.018 3.789-.05a280.94 280.94 0 0 0 150.666-44.941c.64-.445 1.28.444.854 1.084a221.16 221.16 0 0 1-172.267 70.453A155.45 155.45 0 0 1 42.72 289.067a160.87 160.87 0 0 1 64.622-128.836a157.57 157.57 0 0 1 92.96-30.684h50.009a140.7 140.7 0 0 0 103.804-45.831a1.96 1.96 0 0 1 1.05-.605a1.99 1.99 0 0 1 2.399 2.133a141.05 141.05 0 0 1-21.813 63.094a1.9 1.9 0 0 0-.25 1.067c.062.77.57 1.431 1.299 1.689c.352.13.735.155 1.102.07a151.2 151.2 0 0 0 105.12-86.684c.242-.39.578-.714.978-.942a2.67 2.67 0 0 1 2.613 0M237.032 249.316a2.81 2.81 0 0 1 2.666 2.667v36.302c0 21.482-17.415 38.898-38.897 38.898c-21.483 0-38.898-17.416-38.898-38.898s17.415-38.898 38.898-38.898Z"/></svg>
                <span>Blazor</span>
            </a>
        </div>


        <div class="nav-section">
            <div class="section-label">Backend</div>
            <a href="" class="nav-item" title="Svelte">
                <svg viewBox="0 0 24 24" fill="none">
                    <path
                            d="M18.8 5.2C16.2 2.8 11.6 2.5 8.5 4.5L5.2 6.7C2.8 8.3 2.5 11.5 4.5 13.7L5.2 14.5C4.3 16.4 4.8 18.7 6.5 20.1C9.1 22.2 13.4 21.9 16.3 20L19 18.1C21.3 16.5 21.6 13.4 19.7 11.3L19 10.5C19.8 8.6 19.7 6.7 18.8 5.2Z"
                    />
                    <path
                            d="m8 9.5 3.2-2.1c1.4-.9 3.2-.8 4.4.3M16 14.5l-3.2 2.1c-1.4.9-3.2.8-4.4-.3"
                    />
                </svg>
                <span>Svelte</span>
            </a>

            <a href="" class="nav-item" title="React">
                <svg viewBox="0 0 24 24" fill="none">
                    <circle cx="12" cy="12" r="1.5" />
                    <ellipse cx="12" cy="12" rx="10" ry="4" />
                    <ellipse cx="12" cy="12" rx="10" ry="4" transform="rotate(60 12 12)" />
                    <ellipse cx="12" cy="12" rx="10" ry="4" transform="rotate(120 12 12)" />
                </svg>
                <span>React</span>
            </a>

            <a href="" class="nav-item" title="Angular">
                <svg viewBox="0 0 24 24" fill="none">
                    <path d="M12 2.5 21 5.8 19.6 18.2 12 22 4.4 18.2 3 5.8 12 2.5Z" />
                    <path d="m7.5 16.5 4.5-10 4.5 10M9.2 13h5.6" />
                </svg>
                <span>Angular</span>
            </a>
        </div>

</aside>


    <!-- Main content -->
    <main class="app-content">
        <button
                class="mobile-menu-button"
                onclick={() => isMobileOpen = true}
                aria-label="Open sidebar"
        >
            <svg viewBox="0 0 24 24" fill="none">
                <path d="M4 6h16M4 12h16M4 18h16" />
            </svg>
        </button>
    </main>
</div>

<style>
    .app-shell {
        --current-sidebar-width: var(--sidebar-width);

        min-height: 100vh;
    }

    .app-shell.collapsed {
        --current-sidebar-width: var(--sidebar-collapsed-width);
    }

    /* Sidebar */

    .sidebar {
        position: fixed;
        z-index: 80;
        inset: 0 auto 0 0;

        display: flex;
        flex-direction: column;
        width: var(--current-sidebar-width);
        height: 100vh;
        padding: 14px 10px;

        background: var(--color-bg);
        border-right: 1px solid var(--color-border);
        box-shadow: var(--shadow-sidebar);

        transition: width 250ms cubic-bezier(.2, .8, .2, 1);
        overflow: hidden;
    }

    /* Header */

    .sidebar-header {
        display: flex;
        align-items: center;
        justify-content: space-between;
        min-height: 42px;
        margin-bottom: 24px;
        padding: 0 5px;
    }

    .brand {
        display: flex;
        align-items: center;
        gap: 10px;
        min-width: 0;
        color: var(--color-text);
        font-weight: 600;
        font-size: 14px;
        white-space: nowrap;
    }

    .brand-icon {
        display: grid;
        place-items: center;
        flex-shrink: 0;
        width: 30px;
        height: 30px;

        color: white;
        background: var(--color-primary);
        border-radius: var(--radius-md);

        font-size: 15px;
        font-weight: 700;
    }

    .brand-name {
        transition: opacity 150ms ease;
    }

    /* Buttons */

    .icon-button {
        display: grid;
        place-items: center;
        flex-shrink: 0;
        width: 30px;
        height: 30px;
        padding: 0;

        color: var(--color-text-secondary);
        background: transparent;
        border: 0;
        border-radius: var(--radius-sm);

        transition: background var(--transition-fast);
    }

    .icon-button:hover {
        background: var(--color-surface-hover);
        color: var(--color-text);
    }

    .icon-button svg {
        width: 17px;
        height: 17px;
        stroke: currentColor;
        stroke-width: 1.6;
        stroke-linecap: round;
        stroke-linejoin: round;
    }

    .mobile-close {
        display: none;
    }

    /* Actions */

    .sidebar-action svg {
        flex-shrink: 0;
        width: 18px;
        height: 18px;
        stroke: currentColor;
        stroke-width: 1.7;
        stroke-linecap: round;
        stroke-linejoin: round;
    }

    .sidebar-action span {
        flex: 1;
    }

    .sidebar-action kbd {
        color: var(--color-text-muted);
        font-family: var(--font-mono);
        font-size: 9px;
        opacity: .8;
    }

    /* Navigation */

    .sidebar-nav {
        flex: 1;
        overflow-y: auto;
        overflow-x: hidden;
    }

    .nav-section {
        margin-bottom: 25px;
    }

    .section-label {
        display: block;
        margin: 0 10px 9px;

        color: var(--color-text-muted);
        font-size: 10px;
        font-weight: 600;
        letter-spacing: .07em;
        text-transform: uppercase;
        white-space: nowrap;
    }

    .nav-item {
        position: relative;

        display: flex;
        align-items: center;
        gap: 12px;
        width: 100%;
        min-height: 36px;
        margin-bottom: 2px;
        padding: 0 10px;

        color: var(--color-text-secondary);
        background: transparent;
        border-radius: var(--radius-md);

        font-size: 13px;
        text-decoration: none;
        white-space: nowrap;

        transition:
                background var(--transition-fast),
                color var(--transition-fast);
    }

    .nav-item:hover {
        color: var(--color-text);
        background: var(--color-surface-hover);
    }

    .nav-item.active {
        color: var(--color-text);
        background: var(--color-surface-hover);
        font-weight: 500;
    }

    .nav-item.active::before {
        content: "";
        position: absolute;
        left: 0;
        top: 9px;
        bottom: 9px;
        width: 2px;
        background: var(--color-primary);
        border-radius: var(--radius-full);
    }

    .nav-item svg {
        flex-shrink: 0;
        width: 17px;
        height: 17px;

        stroke: currentColor;
        stroke-width: 1.6;
        stroke-linecap: round;
        stroke-linejoin: round;
    }

    .nav-item span {
        overflow: hidden;
        text-overflow: ellipsis;
    }

    /* Bottom */

    .sidebar-bottom {
        padding-top: 12px;
        border-top: 1px solid var(--color-border);
    }

    .profile {
        display: flex;
        align-items: center;
        gap: 9px;
        min-height: 48px;
        margin-top: 8px;
        padding: 5px;

        border-radius: var(--radius-md);
        transition: background var(--transition-fast);
    }

    .profile:hover {
        background: var(--color-surface-hover);
    }

    .avatar {
        display: grid;
        place-items: center;
        flex-shrink: 0;
        width: 30px;
        height: 30px;

        color: var(--color-primary);
        background: var(--color-primary-soft);
        border-radius: var(--radius-md);

        font-size: 12px;
        font-weight: 600;
    }

    .profile-info {
        display: flex;
        flex: 1;
        flex-direction: column;
        min-width: 0;
        overflow: hidden;
    }

    .profile-name {
        color: var(--color-text);
        font-size: 12px;
        font-weight: 500;
    }

    .profile-description {
        color: var(--color-text-muted);
        font-size: 10px;
    }

    .profile-menu {
        display: grid;
        place-items: center;
        width: 25px;
        height: 25px;
        padding: 0;
        color: var(--color-text-muted);
        background: transparent;
        border: 0;
        border-radius: var(--radius-sm);
    }

    .profile-menu svg {
        width: 17px;
        height: 17px;
        stroke: currentColor;
        stroke-width: 1.5;
    }

    /* Collapsed sidebar */

    .collapsed .sidebar {
        padding-inline: 8px;
    }

    .collapsed .sidebar-header {
        justify-content: center;
        padding: 0;
    }

    .collapsed .brand {
        display: none;
    }

    .collapsed .collapse-button {
        transform: rotate(180deg);
    }

    .collapsed .sidebar-action {
        justify-content: center;
        padding-inline: 0;
    }

    .collapsed .sidebar-action span,
    .collapsed .sidebar-action kbd,
    .collapsed .section-label,
    .collapsed .nav-item span,
    .collapsed .profile-info,
    .collapsed .profile-menu {
        display: none;
    }

    .collapsed .nav-item {
        justify-content: center;
        padding-inline: 0;
    }

    .collapsed .nav-item.active::before {
        left: -8px;
    }

    .collapsed .profile {
        justify-content: center;
        padding: 5px 0;
    }

    /* Main content */

    .app-content {
        min-height: 100vh;
        margin-left: var(--current-sidebar-width);
        transition: margin-left 250ms cubic-bezier(.2, .8, .2, 1);
    }

    /* Mobile */

    .mobile-menu-button {
        display: none;
    }

    .mobile-backdrop {
        display: none;
    }

    @media (max-width: 760px) {
        .sidebar {
            width: min(280px, 85vw);
            transform: translateX(-100%);
            transition: transform 250ms cubic-bezier(.2, .8, .2, 1);
        }

        .mobile-open .sidebar {
            transform: translateX(0);
        }

        .mobile-open .sidebar .brand {
            display: flex;
        }

        .mobile-open .sidebar .brand-name,
        .mobile-open .sidebar .sidebar-action span,
        .mobile-open .sidebar .section-label,
        .mobile-open .sidebar .nav-item span,
        .mobile-open .sidebar .profile-info,
        .mobile-open .sidebar .profile-menu {
            display: initial;
        }

        .mobile-open .sidebar .sidebar-header {
            justify-content: space-between;
        }

        .mobile-open .sidebar .sidebar-actions .sidebar-action,
        .mobile-open .sidebar .nav-item {
            justify-content: flex-start;
            padding-inline: 10px;
        }

        .mobile-open .sidebar .profile {
            justify-content: flex-start;
        }

        .collapse-button {
            display: none;
        }

        .mobile-close {
            display: grid;
        }

        .app-content {
            margin-left: 0;
            padding-top: 55px;
        }

        .mobile-menu-button {
            position: fixed;
            z-index: 70;
            top: 16px;
            left: 16px;

            display: grid;
            place-items: center;
            width: 34px;
            height: 34px;

            color: var(--color-text-secondary);
            background: var(--color-surface);
            border: 1px solid var(--color-border);
            border-radius: var(--radius-md);
        }

        .mobile-menu-button svg {
            width: 18px;
            height: 18px;
            stroke: currentColor;
            stroke-width: 1.7;
            stroke-linecap: round;
        }

        .mobile-backdrop {
            position: fixed;
            z-index: 75;
            inset: 0;
            display: block;

            background: rgb(0 0 0 / 35%);
            border: 0;
        }
    }

    @media (prefers-reduced-motion: reduce) {
        .sidebar,
        .app-content,
        .nav-item,
        .sidebar-action {
            transition: none;
        }
    }
</style>
