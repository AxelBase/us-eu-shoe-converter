<script lang="ts">
	import { base } from '$app/paths';
</script>

<svelte:head>
	<title>Privacy Policy | US to EU Shoe Size Converter</title>
	<meta name="description" content="Our US to EU Shoe Size Converter is a fully client-side tool that collects no personal data and processes everything locally in your browser." />
	<meta property="og:title" content="Privacy Policy | US to EU Shoe Size Converter" />
	<meta property="og:description" content="Our US to EU Shoe Size Converter is a fully client-side tool that collects no personal data and processes everything locally in your browser." />
	<meta property="og:url" content="{base}/privacy" />
	<meta property="og:type" content="article" />
	<meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container fade-in post-layout">
	<div class="breadcrumbs">
		<a href="{base}/">Home</a>
		<span>/</span>
		<p>Privacy Policy</p>
	</div>

	<article class="prose">
		<h1>Privacy Policy</h1>

		<p class="post-meta">Effective Date: March 26, 2026</p>

		<h2>1. Introduction</h2>
		<p>Welcome to the <strong>US to EU Shoe Size Converter</strong>, a simple, client-side web utility. This Privacy Policy explains our commitment to protecting your privacy. Because the entire tool runs directly in your browser, <strong>we do not collect, store, or process any personal information</strong>. Our goal is to provide a fast and accurate shoe size conversion experience while maintaining complete user privacy.</p>

		<h2>2. Information We Do Not Collect</h2>
		<p>The converter operates entirely on your device. We do not collect any of the following:</p>
		<ul>
			<li><strong>Personal Identifiable Information</strong>: Names, email addresses, or any contact details.</li>
			<li><strong>Usage or Technical Data</strong>: IP addresses, browser type, device information, or location data.</li>
			<li><strong>Input Data</strong>: Any US or EU shoe sizes you enter are processed locally and never transmitted to our servers or any third party.</li>
			<li><strong>Analytics or Tracking Data</strong>: We do not use cookies, Google Analytics, tracking pixels, or any monitoring tools.</li>
		</ul>
		<p>All calculations, including the live bidirectional conversion and five-decimal formatting, happen <strong>exclusively in your browser</strong>. Your data never leaves your device.</p>

		<h2>3. How the Tool Works</h2>
		<p>When you use the converter:</p>
		<ul>
			<li>You enter numbers in the US or EU fields.</li>
			<li>The tool instantly performs the simple calculation (EU = US + 33 or US = EU - 33) using JavaScript.</li>
			<li>Results are displayed to exactly five decimal places with immediate visual feedback for invalid input.</li>
			<li>No data is sent over the internet at any time.</li>
		</ul>
		<p>The application is completely <strong>stateless</strong>. Any temporary values exist only while the page is open and are cleared when you close or refresh the browser tab.</p>

		<h2>4. Third-Party Services</h2>
		<p>We do not integrate any third-party services that collect data. The site uses Bootstrap via CDN for styling and standard web technologies. These resources do not track or identify users. All core functionality remains fully client-side.</p>

		<h2>5. Cookies and Tracking</h2>
		<p>This website <strong>does not use cookies</strong> or any tracking technologies. Your session with the converter is private and temporary.</p>

		<h2>6. Data Security</h2>
		<p>Since we do not collect or store any information, there is no risk of data breaches from our side. We recommend using a secure browser and keeping your device updated for general online safety.</p>

		<h2>7. Children's Privacy</h2>
		<p>The tool is intended for general use and is not directed at children under 13. We do not knowingly collect any information from children.</p>

		<h2>8. International Users</h2>
		<p>Because no personal data is collected or processed, the tool complies by design with major privacy regulations including <strong>GDPR</strong> and <strong>CCPA</strong>.</p>

		<h2>9. Changes to This Policy</h2>
		<p>We may update this Privacy Policy occasionally. Any changes will be posted on this page with a new effective date. Continued use of the converter after changes constitutes acceptance of the updated policy.</p>

		<h2>10. Contact Us</h2>
		<p>If you have any questions about this Privacy Policy, feel free to reach out via the contact information on our site.</p>

		<p class="italic-note">This Privacy Policy reflects our strong commitment to a <strong>no-data-collection</strong> approach, allowing you to use the shoe size converter with complete peace of mind.</p>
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

	.prose ul {
		list-style-type: '→ ';
		padding-left: 1.5rem;
		color: var(--text-primary);
	}

	.prose ul li::marker {
		color: var(--accent-primary);
	}

	.prose ul li {
		padding-left: 0.5rem;
		margin-bottom: 0.5rem;
	}

	.prose .italic-note {
		font-style: italic;
		color: var(--text-secondary);
		text-align: center;
		margin-top: 3rem;
	}
</style>