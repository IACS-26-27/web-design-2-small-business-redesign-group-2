<script>
import SiteHeader from './lib/SiteHeader.svelte';
  import ProcessCircle from './lib/ProcessCircle.svelte';
  import OurPhilosphyQuote from './lib/OurPhilosphyQuote.svelte';
</script>

<!-- Instructor starter, drafted with OpenAI Codex: a neutral placeholder, not a business design. -->
<main>
<header>
  <img src="./screenshot2.png" alt="Industrial Motions Engineering logo" />
</header>

  <p>Replace this example with the first component from your own plan.</p>
  <p><a href="citations.html">Sources and AI acknowledgments</a></p>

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
    <!-- AI-generated code ends here. -->
  </div>
</section>
</main>


<style>
 img{
  display: block;
  margin-inline: auto;
}

</style>
