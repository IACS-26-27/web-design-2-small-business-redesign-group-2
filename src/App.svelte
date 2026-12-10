<script>
import SiteHeader from './lib/SiteHeader.svelte';
  import ProcessCircle from './lib/ProcessCircle.svelte';
  import OurPhilosphyQuote from './lib/OurPhilosphyQuote.svelte';

  // AI-generated code starts here — tool: Copilot (GitHub Copilot SDK in VS Code).
  // Student prompt: Animate the logo on click to show the company name from its alt text.
  let showLogoName = $state(false);
  const logoAlt = 'Industrial Motions Engineering, Inc. logo';
  const companyName = logoAlt.replace(/ logo$/i, '');
  // AI-generated code ends here.
</script>

<!-- Instructor starter, drafted with OpenAI Codex: a neutral placeholder, not a business design. -->
<main>
<header class="logo-header">
  <!-- AI-generated code starts here — tool: Copilot (GitHub Copilot SDK in VS Code).
  Student prompt: Animate the logo on click to show its company name, position the name on the right, and match the attached bold two-line text. -->
  <button
    class="logo-image-button"
    type="button"
    aria-expanded={showLogoName}
    aria-controls="company-name"
    onclick={() => showLogoName = !showLogoName}
  >
    <img src="./screenshot2.png" alt={logoAlt} />
  </button>
  <span id="company-name" class="logo-name" class:visible={showLogoName} aria-hidden={!showLogoName}>
    {companyName}
  </span>
  <!-- AI-generated code ends here. -->
  </header>


  <section class="process-grid" aria-labelledby="process-heading">
  <h2 id="process-heading">Our Engineering Process</h2>

  <div class="cards">
    <!-- AI-generated code starts here — tool: Copilot (GitHub Copilot SDK in VS Code).
    Student prompt: Implement the earlier suggestions for process photos and card layout. -->
    <ProcessCircle
      stepNumber="01"
      title="Concept"
      imgUrl="./concept.jpeg"
      imageAlt="Concept development process"
      description="We can either 
      take your pre-existing concept or use our 
      engineering know-how to bring your idea to life, 
      helping you make important decisions about the purpose, 
      function and use of the part or parts to be designed" 
    />
   
    <ProcessCircle
      stepNumber="02"
      title="CAD"
      imgUrl="./CAD.jpeg"
      imageAlt="CAD design process"
      description="Your concept comes alive 
      through advanced 3D modeling software 
      including Solidworks and CAMWorks. 
      We'll do all the heavy lifting to make sure 
      your parts will come out just the way you envision."
    />

    <ProcessCircle
      stepNumber="03"
      title="Prototype"
      imgUrl="./prototype.jpeg"
      imageAlt="Prototype development process"
      description="Next, we head to the 
      machine shop to prototype your part, 
      using our advanced machinery and 
      expertise to produce versions of your 
      part that will help us ready it for final 
      production."
      />

    <ProcessCircle
    stepNumber="04"
    title="Low Volume to High Volume Production"
    imgUrl="./LV-HV.jpeg"
    imageAlt="Low- to high-volume production process"
    description="Because of our expansive facility, 
    IME has the capacity to handle all types of 
    production volume and can deliver on projects of 
    just about any size. We will work with you to 
    establish a timeline for production."
    />

    <ProcessCircle
    stepNumber="05"
    title="Assembly"
    imgUrl="./assembly.jpeg"
    imageAlt="Assembly process"
    description="All assembly work takes place 
    on-site and in IME's professional, capable hands. 
    This means that the final product will be 
    quality-assured and each component will inspected 
    for precision engineering."
    />

    <ProcessCircle
    stepNumber="06"
    title="Completion"
    imgUrl="./completion.jpeg"
    imageAlt="Completed manufacturing project"
    description="When we deliver your part(s), we are 
    always here to help you refine the part or with 
    additional parts or services. No matter the kind 
    of project, get in touch today to find out how 
    IME can help you."
    />

    <div class= "owner">
    <p>Joe Fustolo, Jr. Owner</p>
    </div>
    <!-- AI-generated code ends here. -->
  </div>
</section>
</main>


<style>
 img{
  display: block;
  margin-inline: auto;
}

/* AI-generated code starts here — tool: Copilot (GitHub Copilot SDK in VS Code).
Student prompt: Keep the logo on the left and animate the company name into view on its right, matching the attached bold two-line text. */
.logo-header {
  display: flex;
  align-items: center;
  justify-content: flex-start;
  gap: 0.75rem;
}

.logo-image-button {
  display: block;
  flex: 0 0 auto;
  margin: 0;
  padding: 0;
  border: 0;
  background: transparent;
  font: inherit;
  cursor: pointer;
}

.logo-image-button:focus-visible {
  outline: 3px solid #126caf;
  outline-offset: 4px;
}

.logo-name {
  display: block;
  max-width: 0;
  min-width: 0;
  overflow: hidden;
  opacity: 0;
  white-space: normal;
  color: #080808;
  font-family: Arial, Helvetica, sans-serif;
  font-size: clamp(1.5rem, 3.2vw, 2.25rem);
  font-weight: 700;
  line-height: 1.05;
  transform: translateX(-0.4rem);
  transition: max-width 250ms ease, opacity 250ms ease, transform 250ms ease;
}

.logo-name.visible {
  max-width: 24rem;
  opacity: 1;
  transform: translateX(0);
}

@media (prefers-reduced-motion: reduce) {
  .logo-name {
    transition: none;
  }
}

/* AI-generated code ends here. */
</style>
