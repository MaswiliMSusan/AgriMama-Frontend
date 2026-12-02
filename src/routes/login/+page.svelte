<script>
	import { goto } from '$app/navigation';
</script>

<svelte:head>
	<title>Login | AgriMama</title>
	<meta name="description" content="Choose your AgriMama sign-in portal." />
</svelte:head>

<div class="login-page">
	<div class="login-container">
		<div class="brand">
			<div class="brand-icon">A</div>
			<div><h1>AgriMama</h1><p>Growing smarter, together.</p></div>
		</div>
		<div class="login-card">
			<div class="welcome">
				<h2>Welcome to AgriMama</h2>
				<p>Choose the sign-in portal that matches your account.</p>
			</div>
			<div class="portal-options">
				<a class="portal-card" href="/login/farmer">
					<span class="portal-icon">🌱</span>
					<span><strong>Farmer login</strong><small>Sign in with your phone number or create a farmer account.</small></span>
					<span class="portal-arrow">→</span>
				</a>
				<a class="portal-card" href="/login/admin">
					<span class="portal-icon">🔐</span>
					<span><strong>Admin / Staff login</strong><small>Secure access for AgriMama administrators and staff.</small></span>
					<span class="portal-arrow">→</span>
				</a>
			</div>
			<div class="security-note"><span>🔒</span>Your account and information are securely protected.</div>
		</div>
		<p class="footer">© {new Date().getFullYear()} AgriMama. All rights reserved.</p>
	</div>
</div>

<style>
	.login-page { min-height: 100vh; display: flex; align-items: center; justify-content: center; padding: 32px 20px; background: #f5f8f3; }
	.login-container { width: 100%; max-width: 480px; }
	.brand { display: flex; align-items: center; justify-content: center; gap: 12px; margin-bottom: 30px; }
	.brand-icon { width: 48px; height: 48px; display: grid; place-items: center; border-radius: 14px; background: #28794b; color: white; font-size: 25px; font-weight: 800; }
	.brand h1 { margin: 0; color: #234c35; font-size: 25px; font-weight: 800; }
	.brand p { margin: 3px 0 0; color: #78877c; font-size: 13px; }
	.login-card { padding: 36px; background: white; border: 1px solid #e8eee7; border-radius: 18px; box-shadow: 0 12px 40px rgba(35, 76, 53, 0.07); }
	.welcome { margin-bottom: 27px; }
	.welcome h2 { margin: 0 0 8px; color: #263b2d; font-size: 25px; font-weight: 750; }
	.welcome p { margin: 0; color: #78877c; font-size: 14px; }
	.portal-options { display: grid; gap: 14px; }
	.portal-card { display: grid; grid-template-columns: 48px 1fr 20px; align-items: center; gap: 14px; padding: 18px; border: 1px solid #e1eae0; border-radius: 12px; color: #263b2d; text-decoration: none; transition: border-color .2s, transform .2s, box-shadow .2s; }
	.portal-card:hover { border-color: #8bb99a; transform: translateY(-2px); box-shadow: 0 8px 20px rgba(35,76,53,.07); }
	.portal-icon { width: 46px; height: 46px; display: grid; place-items: center; border-radius: 12px; background: #edf5ed; font-size: 23px; }
	.portal-card strong { display: block; margin-bottom: 4px; color: #234c35; font-size: 15px; }
	.portal-card small { display: block; color: #78877c; font-size: 12px; line-height: 1.5; }
	.portal-arrow { color: #28794b; font-size: 22px; }
	.security-note { display: flex; justify-content: center; align-items: center; gap: 8px; margin-top: 25px; color: #87938a; font-size: 11px; text-align: center; }
	.footer { margin-top: 25px; color: #9aa49d; font-size: 12px; text-align: center; }
	@media (max-width: 480px) { .login-card { padding: 25px 20px; } .portal-card { padding: 14px; grid-template-columns: 42px 1fr 18px; gap: 10px; } .portal-icon { width: 40px; height: 40px; } }
</style>
