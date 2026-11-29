<script>
import SiteHeader from './lib/SiteHeader.svelte';
  import ProcessStepCard from './lib/ProcessStepCard.svelte';
  import OurPhilosphyQuote from './lib/OurPhilosphyQuote.svelte';
</script>

<!-- Instructor starter, drafted with OpenAI Codex: a neutral placeholder, not a business design. -->
<main>
<header>
  <img src="screenshot2.png" alt="Industrial Motions Engineering logo" />
</header>
  <p>
    Read README.md, choose your business, and complete PLAN.md before building.
  </p>
  <section aria-labelledby="example-heading">
  
  </section>
  <p>Replace this example with the first component from your own plan.</p>
  <p><a href="citations.html">Sources and AI acknowledgments</a></p>

  <section class="process-grid" aria-labelledby="process-heading">
  <h2 id="process-heading">Our Engineering Process</h2>

  <div class="cards">
    <ProcessStepCard
      stepNumber="01"
      title="Concept"
      description="We can either 
      take your pre-existing concept or use our 
      engineering know-how to bring your idea to life, 
      helping you make important decisions about the purpose, 
      function and use of the part or parts to be designed.."
    />
    <ProcessStepCard
      stepNumber="02"
      title="CAD"
      description="Your concept comes alive 
      through advanced 3D modeling software 
      including Solidworks and CAMWorks. 
      We'll do all the heavy lifting to make sure 
      your parts will come out just the way you envision."
    />
    <ProcessStepCard
      stepNumber="03"
      title="Prototype"
      description="Next, we head to the 
      machine shop to prototype your part, 
      using our advanced machinery and 
      expertise to produce versions of your 
      part that will help us ready it for final 
      production."
    />
  </div>
</section>
</main>


<style>
 img{
  display: block;
  margin-inline: auto;
}

</style>
