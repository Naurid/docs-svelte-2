
<script lang="ts">

    import ThemeToggle from "./ThemeToggle.svelte";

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
                <span class="brand-icon">
                    <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32">
	                    <path d="M11 9 L21 23" fill="none" stroke-width="3.2" stroke-linecap="round" />
                    </svg>
                </span>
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

            <a href="" class="nav-item" title=".Net">
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32" width="32" height="32"><path fill="currentColor" d="M4.224 10.089v11.667h1.365v-8.438a13 13 0 0 0-.068-1.599h.052q.15.384.37.729l6 9.302h1.672V10.089h-1.359v8.203c-.016.573.016 1.146.083 1.714h-.031a14 14 0 0 0-.474-.781L5.995 10.09zm12.417 0v11.667h6.203l.005-1.281h-4.813v-4.047h4.214v-1.229h-4.214v-3.875h4.521V10.09zm7.25 0v1.234h3.354v10.432h1.365V11.323h3.391v-1.234zm-23.021 10a.86.86 0 0 0-.609.276a.9.9 0 0 0-.26.641a.901.901 0 0 0 1.542.641c.172-.167.271-.401.271-.641s-.099-.474-.271-.641a.88.88 0 0 0-.641-.276H.871z"/></svg>
                <span>.Net</span>
            </a>

            <a href="" class="nav-item" title="Rust">
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32" width="32" height="32"><path fill="currentColor" d="m31.584 15.615l-1.329-.823a7 7 0 0 0-.036-.385l1.141-1.063a.463.463 0 0 0-.152-.765l-1.459-.543a9 9 0 0 0-.113-.38l.905-1.26a.454.454 0 0 0-.296-.719l-1.537-.251q-.087-.172-.181-.344l.645-1.416a.45.45 0 0 0-.036-.443a.46.46 0 0 0-.396-.203l-1.563.057a7 7 0 0 0-.245-.303l.36-1.516a.46.46 0 0 0-.552-.552l-1.516.36a6 6 0 0 0-.303-.245l.057-1.563a.455.455 0 0 0-.645-.432l-1.416.645c-.115-.061-.229-.124-.349-.181l-.251-1.537a.458.458 0 0 0-.719-.296l-1.26.905q-.188-.06-.375-.113L19.415.796a.458.458 0 0 0-.76-.157l-1.063 1.147a7 7 0 0 0-.391-.041L16.384.421a.454.454 0 0 0-.776 0l-.823 1.324q-.197.015-.385.041L13.337.639a.46.46 0 0 0-.765.157l-.543 1.453c-.129.036-.249.077-.38.113l-1.26-.905a.458.458 0 0 0-.719.296L9.419 3.29c-.115.057-.228.12-.343.181l-1.417-.645a.455.455 0 0 0-.645.432l.052 1.563q-.15.119-.297.245l-1.52-.36a.458.458 0 0 0-.548.552l.355 1.516c-.084.099-.161.197-.245.303L3.254 7.02a.456.456 0 0 0-.432.645l.647 1.416l-.188.344l-1.536.251a.46.46 0 0 0-.297.719l.912 1.26a9 9 0 0 0-.115.38l-1.459.543a.46.46 0 0 0-.151.765l1.14 1.063a7 7 0 0 0-.036.385l-1.328.823a.45.45 0 0 0 0 .771l1.328.823q.013.198.036.385l-1.14 1.068a.454.454 0 0 0 .151.76l1.459.548q.052.186.115.375l-.912 1.26a.458.458 0 0 0 .301.719l1.537.251q.087.172.183.344l-.647 1.416a.456.456 0 0 0 .432.645l1.557-.052c.084.1.161.199.251.297l-.36 1.521a.456.456 0 0 0 .548.547l1.52-.355c.099.084.199.161.303.245l-.057 1.557a.453.453 0 0 0 .645.432l1.417-.645q.172.092.343.187l.256 1.537a.455.455 0 0 0 .713.296l1.265-.911q.188.06.375.113l.548 1.459a.452.452 0 0 0 .76.152l1.063-1.141q.192.026.385.041l.823 1.328a.457.457 0 0 0 .776 0l.823-1.328c.131-.009.256-.025.385-.041l1.063 1.141a.456.456 0 0 0 .76-.152l.548-1.459q.186-.053.375-.113l1.26.911a.456.456 0 0 0 .719-.296l.251-1.537q.179-.094.349-.187l1.416.645a.457.457 0 0 0 .645-.432l-.057-1.557c.105-.084.204-.161.297-.245l1.521.355a.46.46 0 0 0 .552-.547l-.36-1.521q.127-.148.245-.297l1.563.052a.455.455 0 0 0 .432-.645l-.645-1.416q.093-.172.181-.344l1.537-.251a.458.458 0 0 0 .296-.719l-.905-1.26l.113-.375l1.453-.548a.455.455 0 0 0 .157-.76l-1.141-1.068c.011-.124.027-.255.036-.385l1.329-.823a.45.45 0 0 0 0-.771zm-8.881 11c-1.224-.26-.833-2.099.396-1.839a.94.94 0 0 1-.396 1.839m-.448-3.047a.853.853 0 0 0-1.015.661l-.475 2.192A11.5 11.5 0 0 1 16 27.453a11.5 11.5 0 0 1-4.864-1.073l-.475-2.197a.85.85 0 0 0-1.016-.656l-1.937.411a11 11 0 0 1-1.005-1.183h9.443c.105 0 .177-.015.177-.115v-3.337c0-.1-.072-.115-.177-.115h-2.765v-2.12h2.989c.271 0 1.459.077 1.833 1.593c.12.464.381 1.979.557 2.464c.177.547.901 1.629 1.672 1.629h4.704a1 1 0 0 0 .171-.015a11 11 0 0 1-1.067 1.255zM9.197 26.573a.95.95 0 0 1-1.119-.724a.933.933 0 0 1 .724-1.115a.94.94 0 0 1 .395 1.839M5.615 12.047a.945.945 0 0 1-.464 1.271a.95.95 0 0 1-1.255-.505c-.459-1.124 1.192-1.859 1.719-.765zm-1.099 2.609l2.02-.896c.433-.192.625-.697.433-1.129l-.417-.943h1.641v7.38H4.89a11.6 11.6 0 0 1-.375-4.412zm8.869-.713v-2.177h3.896c.203 0 1.421.235 1.421 1.147c0 .76-.937 1.031-1.703 1.031zm14.167 1.958q0 .431-.031.853h-1.188c-.12 0-.167.079-.167.199v.541c0 1.281-.719 1.557-1.355 1.631c-.604.068-1.271-.251-1.353-.62c-.355-2-.948-2.427-1.885-3.167c1.161-.74 2.369-1.823 2.369-3.281c0-1.573-1.079-2.563-1.812-3.047c-1.032-.683-2.172-.817-2.48-.817H7.395a11.55 11.55 0 0 1 6.459-3.652l1.448 1.521a.854.854 0 0 0 1.208.025l1.615-1.547a11.55 11.55 0 0 1 7.911 5.631l-1.109 2.5a.863.863 0 0 0 .437 1.131l2.131.947c.036.381.052.761.052 1.152zM15.303 3.255c.905-.864 2.203.495 1.296 1.36c-.901.781-2.115-.495-1.296-1.36m10.984 8.838a.937.937 0 0 1 1.235-.479c.771.339.744 1.437-.037 1.74c-.787.301-1.541-.495-1.197-1.261z"/></svg>
                <span>Rust</span>
            </a>

            <a href="" class="nav-item" title="Kotlin">
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32" width="32" height="32"><path fill="currentColor" d="m1.734 32l15.068-15.333L32 32zM0 0h16L0 16.667zm17.865 0L0 18.667V32L32 0z"/></svg>
                <span>Kotlin</span>
            </a>
        </div>

        <div class="nav-section">
            <span class="section-label">Frameworks</span>
            <a href="" class="nav-item" title="Tauri">
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" width="24" height="24"><path fill="currentColor" d="M13.912 0a8.72 8.72 0 0 0-8.308 6.139c1.05-.515 2.18-.845 3.342-.976c2.415-3.363 7.4-3.412 9.88-.097s1.025 8.084-2.883 9.45a6.1 6.1 0 0 1-.3 2.762a8.7 8.7 0 0 0 3.01-1.225A8.72 8.72 0 0 0 13.913 0zm.082 6.451a2.284 2.284 0 1 0-.15 4.566a2.284 2.284 0 0 0 .15-4.566m-5.629.27a8.7 8.7 0 0 0-3.031 1.235a8.72 8.72 0 1 0 13.06 9.913a10.2 10.2 0 0 1-3.343.965a6.125 6.125 0 1 1-7.028-9.343a6.114 6.115 0 0 1 .342-2.772zm1.713 6.27a2.284 2.284 0 0 0-2.284 2.283a2.284 2.284 0 0 0 2.284 2.284a2.284 2.284 0 0 0 2.284-2.284a2.284 2.284 0 0 0-2.284-2.284z"/></svg>
                <span>Tauri</span>
            </a>

            <a href="" class="nav-item" title="Unity">
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" width="24" height="24"><g fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2"><path d="m14 3l6 4v7m-2 3l-6 4l-6-4m-2-3V7l6-4"/><path d="m4 7l8 5v9m8-14l-8 5"/></g></svg>
                <span>Unity</span>
            </a>
            <a href="" class="nav-item" title="Avalonia UI">
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" width="24" height="24"><path fill="currentColor" d="M12.034 8.208c-2.003 0-3.627 1.696-3.627 3.789s1.624 3.789 3.627 3.789s3.627-1.697 3.627-3.79s-1.624-3.788-3.627-3.788m-7.392 2.067c.72.211 1.248.902 1.248 1.722s-.528 1.51-1.248 1.721c.752 3.54 3.776 6.188 7.392 6.188c1.316 0 2.554-.35 3.632-.967v.914h3.94v-7.528a5 5 0 0 0 0-.224v-.104c0-4.369-3.39-7.91-7.572-7.91c-3.616 0-6.64 2.648-7.392 6.188m-.5 2.982c.67 0 1.212-.567 1.212-1.266s-.542-1.265-1.212-1.265s-1.211.566-1.211 1.265c0 .7.542 1.266 1.211 1.266M20.682 24H11.8C5.549 23.887.515 18.556.515 12c0-6.627 5.143-12 11.487-12c6.241 0 11.32 5.2 11.483 11.678l-.02 9.743C23.3 22.876 22.12 24 20.683 24"/></svg>
                <span>Avalonia</span>
            </a>
        </div>

        <div class="nav-section">
            <span class="section-label">Courses</span>
            <a href="" class="nav-item" title="Principes d'analyse informatique">
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 14 14" width="14" height="14"><g fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"><path d="M.5.5v13h13"/><path d="M3.5 6.5L6 9l4-6l3.5 2.5"/></g></svg>
                <span>Principes d'analyse informatique</span>
            </a>

            <a href="" class="nav-item" title="Principes algorithmiques et programation">
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 256 256" width="256" height="256"><path fill="currentColor" d="M94 24c-22.37 0-38 19.74-38 48s15.63 48 38 48s38-19.74 38-48s-15.63-48-38-48m0 80c-17.37 0-22-20.11-22-32s4.63-32 22-32s22 20.11 22 32s-4.63 32-22 32m72 32c-22.37 0-38 19.74-38 48s15.63 48 38 48s38-19.74 38-48s-15.63-48-38-48m0 80c-17.37 0-22-20.11-22-32s4.63-32 22-32s22 20.11 22 32s-4.63 32-22 32M145 49.22a8 8 0 0 1 3.11-10.88l24-13.33A8 8 0 0 1 184 32v80a8 8 0 0 1-16 0V45.6l-12.12 6.73A8 8 0 0 1 145 49.22M104 144v80a8 8 0 0 1-16 0v-66.4l-12.12 6.73a8 8 0 0 1-7.76-14l24-13.33a8 8 0 0 1 11.88 7"/></svg>
                <span>Principes algorithmiques et programation</span>
            </a>
            <a href="" class="nav-item" title="Gestion de projet">
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 16 16" width="16" height="16"><path fill="currentColor" d="M11.5 2h-7A2.5 2.5 0 0 0 2 4.5v7A2.5 2.5 0 0 0 4.5 14h7a2.5 2.5 0 0 0 2.5-2.5v-7A2.5 2.5 0 0 0 11.5 2M3 4.5A1.5 1.5 0 0 1 4.5 3H6v3H3zM4.5 13A1.5 1.5 0 0 1 3 11.5V7h3v6zm8.5-1.5a1.5 1.5 0 0 1-1.5 1.5H7V7h6zM13 6H7V3h4.5A1.5 1.5 0 0 1 13 4.5z"/></svg>
                <span>Gestion de projet</span>
            </a>
        </div>

        <div class="nav-section">
            <span class="section-label">CheatSheets</span>
            <a href="" class="nav-item" title="ASCII Table">
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 496 512" width="512" height="512"><path fill="currentColor" d="M21.771 336.508c-23.15-.464-23.15 34.5 0 34.035h95.833l-48.817 117.45c-9.029 21.083 22.85 34.34 31.432 13.07l54.011-130.52h64.094c23.15.464 23.15-34.5 0-34.035zM282.088.01c-6.295.225-12.345 4.023-14.986 10.678L165.16 255.705H17.367c-23.155-.47-23.155 34.5 0 34.031h236.916c23.155.47 23.155-34.5 0-34.03h-52.197L282.69 61.817l180.114 439.174c8.366 21.573 40.683 8.311 31.488-12.922L298.551 10.77C294.925 3.133 288.383-.215 282.088.01"/></svg>
                <span>ASCII Table</span>
            </a>

            <a href="" class="nav-item" title="Docker">
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 34 24" width="24" height="24"><path fill="currentColor" d="M15.21 10.923V7.764h3.533v3.159zM18.743 0v3.267H15.21V0zm4.177 7.77v3.159h-3.533V7.77zm-8.353-3.855v3.213h-3.533V3.915zm4.177 0v3.213H15.21V3.915zm14.834 5.348l.696.482l-.482.914a4.1 4.1 0 0 1-2.434 2.081l-.029.008a7.6 7.6 0 0 1-2.419.321h.01c-1.36 3.409-3.692 6.19-6.652 8.072l-.068.041c-2.937 1.771-6.484 2.819-10.276 2.819q-.3 0-.597-.009l.029.001q-5.89 0-8.889-3.534a10.9 10.9 0 0 1-2.072-4.152l-.016-.076a11 11 0 0 1-.377-2.881q0-.828.117-1.624l-.007.06h23.294l.148.002a5.24 5.24 0 0 0 2.451-.605l-.029.014a4.45 4.45 0 0 1-.64-2.803l-.002.019a5.8 5.8 0 0 1 .871-2.809l-.014.025l.536-.75l.75.536a5.1 5.1 0 0 1 2.189 3.339l.005.031a8.8 8.8 0 0 1 2.208-.05l-.037-.003c.647.024 1.245.22 1.753.542l-.014-.009zM6.215 7.764v3.159H2.681V7.764zm4.177 0v3.159H6.86V7.764zm4.177 0v3.159h-3.535V7.764zm-4.178-3.855v3.213H6.86V3.909z"/></svg>
                <span>Docker</span>
            </a>
            <a href="" class="nav-item" title="Github Actions">
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" width="24" height="24"><path fill="currentColor" fill-rule="evenodd" d="M11.999 1C5.926 1 1 5.925 1 12c0 4.86 3.152 8.983 7.523 10.437c.55.102.75-.238.75-.53c0-.26-.009-.952-.014-1.87c-3.06.664-3.706-1.475-3.706-1.475c-.5-1.27-1.221-1.61-1.221-1.61c-.999-.681.075-.668.075-.668c1.105.078 1.685 1.134 1.685 1.134c.981 1.68 2.575 1.195 3.202.914c.1-.71.384-1.195.698-1.47c-2.442-.278-5.01-1.222-5.01-5.437c0-1.2.428-2.183 1.132-2.952c-.114-.278-.491-1.397.108-2.91c0 0 .923-.297 3.025 1.127A10.5 10.5 0 0 1 12 6.32a10.5 10.5 0 0 1 2.754.37c2.1-1.424 3.022-1.128 3.022-1.128c.6 1.514.223 2.633.11 2.911c.705.769 1.13 1.751 1.13 2.952c0 4.226-2.572 5.156-5.022 5.428c.395.34.747 1.01.747 2.037c0 1.47-.014 2.657-.014 3.017c0 .295.199.637.756.53C19.851 20.979 23 16.859 23 12c0-6.075-4.926-11-11.001-11"/></svg>
                <span>Github Actions</span>
            </a>
        </div>

        <div class="sidebar-bottom">
            <ThemeToggle/>
        </div>
</aside>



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

    .nav-item svg{
        flex-shrink: 0;
        width: 17px;
        height: 17px;

        stroke: currentColor;
        stroke-width: 1.6;
        stroke-linecap: round;
        stroke-linejoin: round;
    }

    .brand-icon svg{
        flex-shrink: 0;
        width: 24px;
        height: 24px;

        stroke: currentColor;
        stroke-width: 3.2;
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
        margin-top: auto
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
