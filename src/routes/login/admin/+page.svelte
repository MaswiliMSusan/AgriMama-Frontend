<script>
	import { goto } from '$app/navigation';
	import { onMount } from 'svelte';
	import { getAuthState } from '#lib/stores/auth.svelte.js';

	const auth = getAuthState();
	let email = $state('');
	let password = $state('');
	let loading = $state(false);
	let errorMessage = $state('');
	let redirecting = $state(false);

	function getHomeRoute(role) {
		if (role === 'admin') return '/admin';
		if (role === 'staff') return '/staff';
		if (role === 'farmer') return '/farmer';
		return '/login/admin';
	}

	onMount(() => auth.initialize());

	$effect(() => {
		const initialized = auth.isInitialized;
		const authenticatedUser = auth.user;
		if (initialized && authenticatedUser && !redirecting) {
			redirecting = true;
			void goto(getHomeRoute(authenticatedUser.role), { replaceState: true }).catch((error) => {
				console.error('Dashboard navigation failed:', error);
				redirecting = false;
				errorMessage = 'Unable to open your dashboard. Please try again.';
			});
		}
	});

	async function handleStaffLogin(event) {
		event.preventDefault();
		errorMessage = '';
		if (!email.trim() || !password) {
			errorMessage = 'Please enter your email and password.';
			return;
		}
		loading = true;
		try {
			await auth.staffLogin(email.trim(), password);
		} catch (error) {
			errorMessage = error instanceof Error ? error.message : 'Unable to sign in. Please try again.';
		} finally {
			loading = false;
		}
	}
</script>

<svelte:head>
	<title>Admin & Staff Sign In | AgriMama</title>
	<meta name="description" content="Secure sign in for AgriMama administrators and staff." />
</svelte:head>

<div class="login-page">
	<div class="login-container">
		<div class="brand">
			<div class="brand-icon">A</div>
			<div><h1>AgriMama</h1><p>Growing smarter, together.</p></div>
		</div>
		<div class="login-card">
			<div class="welcome">
				<h2>Admin / Staff sign in</h2>
				<p>Use your organisation account to access the AgriMama management portal.</p>
			</div>
			{#if errorMessage}<div class="alert error" role="alert">{errorMessage}</div>{/if}
			<form onsubmit={handleStaffLogin}>
				<div class="form-group">
					<label for="email">Email address</label>
					<input id="email" type="email" bind:value={email} placeholder="name@example.com" autocomplete="username" required />
				</div>
				<div class="form-group">
					<label for="password">Password</label>
					<input id="password" type="password" bind:value={password} placeholder="Enter your password" autocomplete="current-password" required />
				</div>
				<button class="submit-button" type="submit" disabled={loading}>{loading ? 'Signing in...' : 'Sign in'}</button>
			</form>
			<a class="switch-login" href="/login">← Back to login options</a>
			<div class="security-note"><span>🔒</span>Management access is securely protected.</div>
		</div>
		<p class="footer">© {new Date().getFullYear()} AgriMama. All rights reserved.</p>
	</div>
</div>

<style>
	.login-page {
		min-height: 100vh;
		display: flex;
		align-items: center;
		justify-content: center;
		padding: 32px 20px;
		background: #f5f8f3;
	}

	.login-container {
		width: 100%;
		max-width: 440px;
	}

	.brand {
		display: flex;
		align-items: center;
		justify-content: center;
		gap: 12px;
		margin-bottom: 30px;
	}

	.brand-icon {
		width: 48px;
		height: 48px;
		display: grid;
		place-items: center;
		border-radius: 14px;
		background: #28794b;
		color: white;
		font-size: 25px;
		font-weight: 800;
	}

	.brand h1 {
		margin: 0;
		color: #234c35;
		font-size: 25px;
		font-weight: 800;
	}

	.brand p {
		margin: 3px 0 0;
		color: #78877c;
		font-size: 13px;
	}

	.login-card {
		padding: 36px;
		background: white;
		border: 1px solid #e8eee7;
		border-radius: 18px;
		box-shadow: 0 12px 40px rgba(35, 76, 53, 0.07);
	}

	.welcome {
		margin-bottom: 27px;
	}

	.welcome h2 {
		margin: 0 0 8px;
		color: #263b2d;
		font-size: 25px;
		font-weight: 750;
	}

	.welcome p {
		margin: 0;
		color: #78877c;
		font-size: 14px;
	}

	.tabs {
		display: grid;
		grid-template-columns: 1fr 1fr;
		gap: 5px;
		padding: 5px;
		margin-bottom: 25px;
		background: #f2f5f1;
		border-radius: 10px;
	}

	.tabs button {
		padding: 11px 8px;
		border: none;
		border-radius: 7px;
		background: transparent;
		color: #718075;
		font-size: 13px;
		font-weight: 650;
		cursor: pointer;
	}

	.tabs button.active {
		background: white;
		color: #28794b;
		box-shadow: 0 2px 7px rgba(0, 0, 0, 0.06);
	}

	.form-group {
		display: flex;
		flex-direction: column;
		gap: 8px;
		margin-bottom: 20px;
	}

	.form-group label {
		color: #34483a;
		font-size: 13px;
		font-weight: 650;
	}

	.form-group input {
		width: 100%;
		box-sizing: border-box;
		padding: 13px 14px;
		border: 1px solid #dce5dc;
		border-radius: 8px;
		outline: none;
		background: white;
		color: #263b2d;
		font-size: 14px;
		transition: border-color 0.2s, box-shadow 0.2s;
	}

	.form-group input:focus {
		border-color: #39875a;
		box-shadow: 0 0 0 3px rgba(57, 135, 90, 0.1);
	}

	.form-group small {
		color: #829087;
		font-size: 12px;
	}

	.submit-button {
		width: 100%;
		padding: 14px;
		border: none;
		border-radius: 8px;
		background: #28794b;
		color: white;
		font-size: 14px;
		font-weight: 700;
		cursor: pointer;
		transition: background 0.2s;
	}

	.submit-button:hover:not(:disabled) {
		background: #1f603a;
	}

	.submit-button:disabled {
		opacity: 0.65;
		cursor: not-allowed;
	}

	.farmer-mode-tabs {
		display: grid;
		grid-template-columns: 1fr 1fr;
		gap: 5px;
		padding: 4px;
		margin: -8px 0 22px;
		border-radius: 9px;
		background: #f2f5f1;
	}

	.farmer-mode-tabs button {
		min-height: 38px;
		border: 0;
		border-radius: 7px;
		background: transparent;
		color: #718075;
		font-size: 12px;
		font-weight: 650;
		cursor: pointer;
	}

	.farmer-mode-tabs button.active {
		background: #fff;
		color: #28794b;
		box-shadow: 0 2px 7px rgba(0, 0, 0, 0.06);
	}

	.form-group select {
		width: 100%;
		box-sizing: border-box;
		padding: 13px 14px;
		border: 1px solid #dce5dc;
		border-radius: 8px;
		outline: none;
		background: #fff;
		color: #263b2d;
		font: inherit;
		font-size: 14px;
	}

	.form-group select:focus {
		border-color: #39875a;
		box-shadow: 0 0 0 3px rgba(57, 135, 90, 0.1);
	}

	.consent-option {
		display: flex;
		align-items: flex-start;
		gap: 10px;
		margin: 2px 0 20px;
		color: #68786d;
		font-size: 12px;
		line-height: 1.55;
		cursor: pointer;
	}

	.consent-option input {
		width: 16px;
		height: 16px;
		flex: 0 0 16px;
		margin: 1px 0 0;
		accent-color: #28794b;
	}

	.back-button {
		display: block;
		width: 100%;
		margin-top: 15px;
		padding: 8px;
		border: none;
		background: transparent;
		color: #28794b;
		font-size: 13px;
		font-weight: 600;
		cursor: pointer;
	}

	.alert {
		padding: 12px 14px;
		margin-bottom: 20px;
		border-radius: 8px;
		font-size: 13px;
		line-height: 1.5;
	}

	.alert.error {
		border: 1px solid #f1cccc;
		background: #fff3f3;
		color: #a52b2b;
	}

	.alert.success {
		border: 1px solid #cce7d2;
		background: #f0faf2;
		color: #28794b;
	}

	.otp-heading {
		margin-bottom: 20px;
	}

	.otp-heading h3 {
		margin: 0 0 7px;
		color: #34483a;
		font-size: 17px;
	}

	.otp-heading p {
		margin: 0;
		color: #78877c;
		font-size: 13px;
		line-height: 1.6;
	}

	.security-note {
		display: flex;
		justify-content: center;
		align-items: center;
		gap: 8px;
		margin-top: 25px;
		color: #87938a;
		font-size: 11px;
		text-align: center;
	}

	.footer {
		margin-top: 25px;
		color: #9aa49d;
		font-size: 12px;
		text-align: center;
	}

	@media (max-width: 480px) {
		.login-card {
			padding: 25px 20px;
		}
	}
</style>
