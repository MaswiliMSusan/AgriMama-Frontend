
<script>
  import { goto, afterNavigate } from "$app/navigation";
  import { setContext } from "svelte";

  import {
    AUTH_CONTEXT,
    createAuthState,
  } from "#lib/stores/auth.svelte.js";

  let { children } = $props();

  const auth = createAuthState();

  setContext(AUTH_CONTEXT, auth);

  let checkingRoute = false;
  let routeReady = $state(false);

  /**
   * Get the dashboard route for a user role.
   * @param {"admin" | "staff" | "farmer" | undefined} role
   * @returns {string}
   */
  function getHomeRoute(role) {
    switch (role) {
      case "admin":
        return "/admin";
      case "staff":
        return "/staff";
      case "farmer":
        return "/farmer";
      default:
        return "/login";
    }
  }

  async function enforceRouteProtection() {
    if (checkingRoute) return;

    const pathname = window.location.pathname;

    // Public routes do not require an authenticated session.
    // This includes the login chooser and the separate farmer/admin login pages.
    const isPublicRoute =
      pathname === "/" || pathname === "/login" || pathname.startsWith("/login/");

    if (pathname === "/") {
      routeReady = true;
      return;
    }

    checkingRoute = true;
    routeReady = false;

    try {
      await auth.initialize();

      const role = auth.user?.role;

      // Login routes are public, but authenticated users go to their dashboard.
      if (isPublicRoute) {
        if (role) {
          await goto(getHomeRoute(role), {
            replace: true,
          });
        }
        return;
      }

      // Protect all dashboard routes.
      if (!role) {
        await goto("/login", {
          replace: true,
        });
        return;
      }

      // Admin protection.
      if (pathname.startsWith("/admin") && role !== "admin") {
        await goto(getHomeRoute(role), {
          replace: true,
        });
        return;
      }

      // Staff protection.
      if (pathname.startsWith("/staff") && role !== "staff") {
        await goto(getHomeRoute(role), {
          replace: true,
        });
        return;
      }

      // Farmer protection.
      if (pathname.startsWith("/farmer") && role !== "farmer") {
        await goto(getHomeRoute(role), {
          replace: true,
        });
        return;
      }
    } catch (error) {
      // A signed-out visitor may receive 401 from /auth/me.
      // That is expected on public login routes, so do not redirect them away.
      const currentPath = window.location.pathname;
      const currentRouteIsPublic =
        currentPath === "/" ||
        currentPath === "/login" ||
        currentPath.startsWith("/login/");

      if (error?.status !== 401) {
        console.error("Route protection failed:", error);
      }

      if (!currentRouteIsPublic) {
        await goto("/login", {
          replace: true,
        });
      }
    } finally {
      checkingRoute = false;
      routeReady = true;
    }
  }

  // Run the route check on initial load and after navigation.
  afterNavigate(() => {
    void enforceRouteProtection();
  });
</script>

{#if routeReady}
  {@render children()}
{:else}
  <div class="auth-loading">
    <div class="loading-content">
      <div class="brand-icon">🌱</div>
      <strong>AgriMama</strong>
      <span>Checking your session...</span>
      <div class="loader"></div>
    </div>
  </div>
{/if}


<svelte:head>
  <title>AgriMama – Your Farming Assistant</title>
  <meta
    name="description"
    content="AgriMama helps farmers access practical farming information and support."
  />

  <!-- Browser and mobile icons -->
  <link rel="icon" href="/images/favicon.ico" sizes="any" />
  <link rel="icon" type="image/png" href="/images/favicon.png" />
  <link rel="icon" type="image/svg+xml" href="/images/favicon.svg" />
  <link rel="apple-touch-icon" href="/images/apple-touch-icon.png" />

  <!-- Link previews for WhatsApp, Facebook, LinkedIn and other platforms -->
  <meta property="og:type" content="website" />
  <meta property="og:url" content="https://agrimama.org/" />
  <meta property="og:title" content="AgriMama – Your Farming Assistant" />
  <meta
    property="og:description"
    content="AgriMama helps farmers access practical farming information and support."
  />
  <meta
    property="og:image"
    content="https://agrimama.org/images/og-image.png"
  />
  <meta property="og:image:width" content="1200" />
  <meta property="og:image:height" content="630" />

  <!-- Twitter / X link preview -->
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="AgriMama – Your Farming Assistant" />
  <meta
    name="twitter:description"
    content="AgriMama helps farmers access practical farming information and support."
  />
  <meta
    name="twitter:image"
    content="https://agrimama.org/images/og-image.png"
  />
</svelte:head>

<style>
  .auth-loading {
    min-height: 100vh;
    display: grid;
    place-items: center;
    background: #f7f9f6;
    color: #233329;
    font-family: Arial, Helvetica, sans-serif;
  }

  .loading-content {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 12px;
  }

  .brand-icon {
    font-size: 35px;
  }

  .loading-content strong {
    font-size: 23px;
    color: #166b45;
  }

  .loading-content span {
    font-size: 13px;
    color: #819086;
  }

  .loader {
    width: 25px;
    height: 25px;
    margin-top: 8px;
    border: 3px solid #dce9df;
    border-top-color: #166b45;
    border-radius: 50%;
    animation: spin 0.8s linear infinite;
  }

  @keyframes spin {
    to {
      transform: rotate(360deg);
    }
  }
</style>
