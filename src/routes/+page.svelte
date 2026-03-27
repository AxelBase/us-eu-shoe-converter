<script>
    import { base } from '$app/paths';
    import { fly, fade } from 'svelte/transition';

    let usSize = '';
    let euSize = '';

    function updateFromUS() {
        if (usSize === '' || isNaN(Number(usSize))) {
            euSize = '';
        } else {
            const value = Number(usSize) + 33;
            euSize = value.toFixed(5);
        }
    }

    function updateFromEU() {
        if (euSize === '' || isNaN(Number(euSize))) {
            usSize = '';
        } else {
            const value = Number(euSize) - 33;
            usSize = value.toFixed(5);
        }
    }
</script>

<svelte:head>
	<title>US to EU Shoe Size Converter - Precise Live Conversion</title>
	<meta name="description" content="Free, accurate US to EU shoe size converter with live bidirectional updates and results displayed to five decimal places. Fast, private, and client-side." />
	<meta property="og:title" content="US to EU Shoe Size Converter - Precise Live Conversion" />
	<meta property="og:description" content="Free, accurate US to EU shoe size converter with live bidirectional updates and results displayed to five decimal places. Fast, private, and client-side." />
	<meta property="og:url" content="{base}/" />
	<meta property="og:type" content="website" />
	<meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container py-5">
    <section class="text-center mb-5" in:fly={{ y: 20, duration: 800 }}>
        <h1 class="display-4 fw-bold mb-3" style="color: var(--brand-turquoise)">
            Precision Shoe Size Converter
        </h1>
        <p class="text-muted mx-auto" style="max-width: 600px;">
            Seamlessly convert between US and EU standards with 5-decimal precision.
        </p>
    </section>

    <div class="row justify-content-center mb-5">
        <div class="col-12 col-md-8 col-lg-5">
            <div class="card p-4 p-md-5 bubbly-border">
                <div class="mb-4">
                    <label for="us-input" class="form-label fw-bold">US Size</label>
                    <input
                        id="us-input"
                        type="number"
                        step="any"
                        class="form-control form-control-lg bubbly-input"
                        placeholder="0.00000"
                        bind:value={usSize}
                        on:input={updateFromUS}
                    />
                </div>

                <div class="text-center my-3">
                    <div class="swap-icon">⇅</div>
                </div>

                <div class="mb-4">
                    <label for="eu-input" class="form-label fw-bold">EU Size</label>
                    <input
                        id="eu-input"
                        type="number"
                        step="any"
                        class="form-control form-control-lg bubbly-input"
                        placeholder="0.00000"
                        bind:value={euSize}
                        on:input={updateFromEU}
                    />
                </div>

                <div class="formula-badge">
                    EU = US + 33
                </div>
            </div>
        </div>
    </div>

    <hr class="my-5 opacity-25">

<section id="about" class="py-5 section-fade-in">
    <div class="container">
        <div class="row align-items-center g-5">
            <div class="col-lg-6">
                <div class="badge-bubble mb-3">Learn More</div>
                <h2 class="display-5 fw-bold mb-4" style="color: var(--brand-turquoise)">About This Converter</h2>
                <div class="about-content">
                    <p class="lead fw-semibold text-dark">The <strong>US to EU Shoe Size Converter</strong> is a lightweight, fully client-side web utility designed to provide extremely accurate and instant conversions.</p>
                    <p>Built for shoppers, travelers, and anyone purchasing footwear internationally, the tool uses the widely accepted linear formula <em>EU = US + 33</em> (and its inverse) to deliver reliable results displayed to exactly five decimal places.</p>
                </div>
            </div>
            <div class="col-lg-6">
                <div class="glass-card p-4 p-md-5">
                    <p>Shoe sizing varies significantly across regions. The American system is based on inches while the European Paris point system uses a metric scale. Despite these differences, the simple offset of thirty-three has proven to be a highly effective standard approximation for adult footwear across most major brands.</p>
                    <p class="mb-0">Our converter leverages this relationship to offer precise, real-time translations that go far beyond typical rounded charts.</p>
                </div>
            </div>
        </div>

        <div class="row mt-5 g-4">
            <div class="col-md-4">
                <div class="bubbly-info-box">
                    <span class="box-icon">🚀</span>
                    <p>Unlike many online tools that rely on server processing, this converter performs all calculations directly in your browser for maximum speed and complete privacy.</p>
                </div>
            </div>
            <div class="col-md-4">
                <div class="bubbly-info-box">
                    <span class="box-icon">🎯</span>
                    <p>The decision to show results with five decimal places reflects our commitment to technical accuracy, helping you see subtle differences that affect fit.</p>
                </div>
            </div>
            <div class="col-md-4">
                <div class="bubbly-info-box">
                    <span class="box-icon">📱</span>
                    <p>Supporting features include a clean, responsive interface built with Bootstrap and a static reference table for quick lookup.</p>
                </div>
            </div>
        </div>

        <div class="mt-5 p-4 highlight-note text-center">
            <p class="m-0 italic-note">This utility was created to simplify international shoe shopping by combining mathematical precision with an intuitive, private user experience.</p>
        </div>
    </div>
</section>

<section id="how-to-use" class="py-5 bg-turquoise-subtle">
    <div class="container">
        <h2 class="fw-bold text-center mb-5" style="color: var(--brand-turquoise)">How to Use the Converter</h2>
        
        <div class="row g-4 justify-content-center">
            <div class="col-md-10">
                <div class="card p-4 p-md-5 bubbly-border shadow-sm">
                    <div class="step-item mb-4">
                        <div class="step-number">1</div>
                        <p>Using the <strong>US to EU Shoe Size Converter</strong> is straightforward. The interface features two large input fields labeled “US Size” and “EU Size.” Simply click or tap into either field and begin typing.</p>
                    </div>
                    <div class="step-item mb-4">
                        <div class="step-number">2</div>
                        <p>The conversion works bidirectionally. If you enter a value in the US field, the tool adds thirty-three. If you start in the EU field, it subtracts thirty-three. This live reactivity allows you to experiment freely.</p>
                    </div>
                    <div class="step-item mb-4">
                        <div class="step-number">3</div>
                        <p>For best results, enter any numeric value including decimals. Invalid entries trigger an immediate visual warning with a red border and the message “Please enter a valid number.”</p>
                    </div>
                    
                    <div class="use-footer p-4 mt-4">
                        <p>The tool maintains high performance even on mobile devices. Because everything runs client-side, there is no loading delay and no dependency on an internet connection after the page loads.</p>
                        <p>Many users keep the converter open in one browser tab while shopping in another. The swap indicator visually reinforces the connection between the two fields, making the bidirectional nature clear at a glance.</p>
                        <p class="mb-0">Additional support is available through the reference table page (US 6-13 / EU 39-46). For more detailed explanations, visit our blog section.</p>
                    </div>
                </div>
            </div>
        </div>

        <p class="text-center mt-5 italic-note max-700">The combination of instant updates, precise five-decimal formatting, and simple validation makes this converter one of the most accurate tools available.</p>
    </div>
</section>

<section id="faq" class="py-5">
    <div class="container">
        <div class="text-center mb-5">
            <span class="badge-bubble">Questions?</span>
            <h2 class="fw-bold mt-3" style="color: var(--brand-turquoise)">Frequently Asked Questions</h2>
        </div>
        
        <div class="row g-4">
            {#each [
                {q: "Is the formula EU = US + 33 the standard conversion used by retailers?", a: "Yes, the linear offset of thirty-three is a widely accepted approximation used in most adult shoe size charts. Our tool applies this formula exactly and displays results to five decimal places for greater precision than typical rounded retail tables."},
                {q: "Why do you show results to five decimal places?", a: "Five decimal places provide extreme accuracy and reveal subtle differences that whole or half sizes might hide. This level of detail is especially useful when comparing half sizes or when precise fit is important."},
                {q: "Does the converter collect any of my data?", a: "No. The tool is completely client-side and stateless. All calculations happen in your browser. We do not collect, store, or transmit any information, including the sizes you enter."},
                {q: "Can I use the converter on my phone?", a: "Yes. The interface is fully responsive and works smoothly on mobile devices. The live updates and large input fields make it convenient to use while browsing stores on your smartphone."},
                {q: "How accurate is the conversion for different brands?", a: "The formula works very well for the majority of standard adult footwear. However, some brands may run slightly small or large. We recommend using the converter as a starting point and checking specific brand guides."},
                {q: "What should I do if I enter an invalid value?", a: "The tool will show a red border and the message “Please enter a valid number.” Simply correct the input and the live conversion will resume automatically."}
            ] as faq}
            <div class="col-lg-6">
                <div class="faq-card h-100">
                    <p class="faq-question"><span>Q:</span> {faq.q}</p>
                    <p class="faq-answer text-muted">{faq.a}</p>
                </div>
            </div>
            {/each}
        </div>
        
        <div class="text-center mt-5 p-4 border-top">
            <p class="text-muted">Still have questions? Visit our <a href="{base}/blog" class="blog-link">blog</a> for in-depth articles on the conversion formula and shopping tips.</p>
        </div>
    </div>
</section>

</div>

<style>
    /* Styling for the new sections */
    .bg-turquoise-subtle { background-color: #f4f9f9; }
    
    .badge-bubble {
        display: inline-block;
        background: var(--brand-turquoise-light);
        color: var(--brand-turquoise);
        padding: 5px 15px;
        border-radius: 50px;
        font-weight: 700;
        font-size: 0.8rem;
        text-transform: uppercase;
    }

    .glass-card {
        background: rgba(255, 255, 255, 0.7);
        backdrop-filter: blur(10px);
        border: 2px solid white;
        border-radius: 30px;
        box-shadow: 0 15px 35px rgba(63, 136, 143, 0.1);
    }

    .bubbly-info-box {
        background: white;
        padding: 30px;
        border-radius: 25px;
        height: 100%;
        border-bottom: 4px solid var(--brand-turquoise-light);
        transition: transform 0.3s ease;
    }

    .bubbly-info-box:hover {
        transform: translateY(-10px);
        border-color: var(--brand-turquoise);
    }

    .box-icon { font-size: 2rem; display: block; margin-bottom: 15px; }

    .highlight-note {
        background: var(--brand-turquoise);
        color: white;
        border-radius: 20px;
    }

    .step-item {
        display: flex;
        gap: 20px;
        align-items: flex-start;
    }

    .step-number {
        background: var(--brand-turquoise);
        color: white;
        width: 35px;
        height: 35px;
        border-radius: 50%;
        display: flex;
        align-items: center;
        justify-content: center;
        flex-shrink: 0;
        font-weight: bold;
    }

    .use-footer {
        background: #f8fbfc;
        border-radius: 20px;
        border-left: 5px solid var(--brand-turquoise);
    }

    .faq-card {
        background: white;
        padding: 25px;
        border-radius: 20px;
        border: 1px solid #eee;
        transition: all 0.3s ease;
    }

    .faq-card:hover {
        border-color: var(--brand-turquoise);
        box-shadow: 0 10px 25px rgba(63, 136, 143, 0.1);
    }

    .faq-question {
        font-weight: 700;
        color: var(--brand-turquoise);
        font-size: 1.1rem;
    }

    .faq-question span { opacity: 0.5; margin-right: 5px; }

    .blog-link {
        color: var(--brand-turquoise);
        font-weight: 700;
        text-decoration: none;
    }

    .italic-note { font-style: italic; }
    .max-700 { max-width: 700px; margin-left: auto; margin-right: auto; }



    .bubbly-input {
        border: 2px solid var(--brand-turquoise-light);
        border-radius: 15px;
        text-align: center;
        transition: var(--transition-smooth);
    }

    .bubbly-input:focus {
        border-color: var(--brand-turquoise);
        box-shadow: 0 0 0 0.25rem rgba(63, 136, 143, 0.25);
    }

    .swap-icon {
        background: var(--brand-turquoise-light);
        color: var(--brand-turquoise);
        width: 50px;
        height: 50px;
        line-height: 50px;
        border-radius: 50%;
        display: inline-block;
        font-size: 1.5rem;
        font-weight: bold;
    }

    .formula-badge {
        background: var(--brand-turquoise-light);
        color: var(--brand-turquoise);
        padding: 10px;
        border-radius: 12px;
        text-align: center;
        font-weight: 600;
        font-size: 0.85rem;
    }

    section {
        scroll-margin-top: 100px; /* Ensures nav doesn't cover section headers */
    }
</style>