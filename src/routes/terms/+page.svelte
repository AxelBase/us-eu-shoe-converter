<script lang="ts">
	import { base } from '$app/paths';
</script>

<svelte:head>
	<title>Terms and Conditions | US to EU Shoe Size Converter</title>
	<meta name="description" content="Terms and Conditions for using the US to EU Shoe Size Converter web utility." />
	<meta property="og:title" content="Terms and Conditions | US to EU Shoe Size Converter" />
	<meta property="og:description" content="Terms and Conditions for using the US to EU Shoe Size Converter web utility." />
	<meta property="og:url" content="{base}/terms" />
	<meta property="og:type" content="article" />
	<meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container fade-in post-layout">
	<div class="breadcrumbs">
		<a href="{base}/">Home</a>
		<span>/</span>
		<p>Terms and Conditions</p>
	</div>

	<article class="prose">
		<h1>Terms and Conditions</h1>

		<p class="post-meta">Effective Date: March 26, 2026</p>

		<h2>1. Introduction</h2>
		<p>These Terms and Conditions govern your use of the <strong>US to EU Shoe Size Converter</strong>, a free, client-side web utility. By accessing or using this tool, you agree to be bound by these terms. If you do not agree, please discontinue use immediately.</p>

		<h2>2. Description of Service</h2>
		<p>The converter is a lightweight, static web application that provides <strong>live bidirectional conversion</strong> between US and EU shoe sizes using the simple linear formula <em>EU = US + 33</em> and its inverse. All processing occurs in your browser with results displayed to exactly five decimal places.</p>

		<h2>3. Accuracy and Limitations</h2>
		<p>The tool aims to deliver highly accurate conversions based on a widely accepted linear approximation. However, <strong>shoe sizing can vary</strong> between brands, styles, and genders. The converter is provided for general guidance only and should be used alongside manufacturer size charts when making purchase decisions. We do not guarantee perfect fit for every shoe.</p>

		<h2>4. Acceptable Use</h2>
		<p>You agree to use the converter only for lawful purposes. You must not attempt to interfere with its operation, introduce harmful code, or use it in any way that could damage the service or other users.</p>

		<h2>5. Intellectual Property</h2>
		<p>The design, layout, and code of the US to EU Shoe Size Converter are protected by copyright. You may use the tool freely for personal and commercial reference, but you may not copy, modify, or redistribute the underlying code without permission.</p>

		<h2>6. No Warranties</h2>
		<p>The converter is provided <strong>“as is”</strong> without any warranties of accuracy, reliability, or fitness for a particular purpose. We do not warrant that the tool will be error-free or uninterrupted.</p>

		<h2>7. Limitation of Liability</h2>
		<p>To the fullest extent permitted by law, we shall not be liable for any indirect, incidental, or consequential damages arising from your use of the converter, including but not limited to incorrect size selections or purchasing decisions.</p>

		<h2>8. Privacy</h2>
		<p>Your privacy is important to us. Please refer to our <strong>Privacy Policy</strong> for details. The tool collects no personal data as it operates entirely client-side.</p>

		<h2>9. Changes to Terms</h2>
		<p>We reserve the right to update these Terms and Conditions at any time. Continued use of the converter after changes are posted constitutes your acceptance of the new terms.</p>

		<h2>10. Governing Law</h2>
		<p>These terms are governed by the laws of the jurisdiction in which the site is hosted. Any disputes shall be resolved in the appropriate courts of that jurisdiction.</p>

		<h2>11. Contact</h2>
		<p>If you have questions about these Terms and Conditions, please contact us through the website.</p>

		<p class="italic-note">By using the <strong>US to EU Shoe Size Converter</strong>, you acknowledge that you have read, understood, and agreed to these Terms and Conditions.</p>
	</article>
</div>

<style>
	.post-layout {
		max-width: 800px;
		padding-top: 2rem;
		padding-bottom: 4rem;
	}

	.breadcrumbs {
		display: flex;
		align-items: center;
		gap: 0.5rem;
		margin-bottom: 1.5rem;
		font-size: 0.9rem;
		color: var(--text-secondary);
	}
	.breadcrumbs a {
		color: var(--accent-secondary);
	}
	.breadcrumbs a:hover {
		text-decoration: underline;
	}
	.breadcrumbs p {
		margin: 0;
	}

	.prose {
		line-height: 1.8;
	}

	.prose .post-meta {
		color: var(--text-secondary);
		font-size: 0.9rem;
		margin-bottom: 2rem;
		border-bottom: 1px solid var(--border-color);
		padding-bottom: 1rem;
	}

	.prose h1, .prose h2 {
		color: var(--accent-secondary);
	}

	.prose h1 {
		font-size: 2.5rem;
		margin-bottom: 0.5rem;
	}

	.prose h2 {
		margin-top: 2.5rem;
		border-bottom: 1px solid var(--secondary-bg);
		padding-bottom: 0.5rem;
	}

	.prose p {
		color: var(--text-primary);
	}


	.prose .italic-note {
		font-style: italic;
		color: var(--text-secondary);
		text-align: center;
		margin-top: 3rem;
	}
</style>