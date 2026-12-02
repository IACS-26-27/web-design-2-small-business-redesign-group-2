<script>
// AI-generated code starts here — tool: Copilot (GitHub Copilot SDK in VS Code).
// Student prompt: Make the process tag a button that reveals its description and image when clicked.
let {
    stepNumber="01",
    title="Step Title",
    description="Step Description Goes Here",
    imgUrl=null,
    imageAlt=""
} = $props();
let expanded = $state(false);
// AI-generated code ends here.
</script>
<style>
  /* AI-generated code starts here — tool: Copilot (GitHub Copilot SDK in VS Code).
  Student prompt: Make the process tag a button that reveals its description and image when clicked. */
  .process-card {
    border: 1px solid #d0d7de;
    border-radius: 8px;
    padding: 1.25rem;
    background-color: #f8fafc;
  }

  .process-toggle {
    display: block;
    width: 100%;
    padding: 0.25rem;
    border: 0;
    border-radius: 4px;
    background: transparent;
    color: inherit;
    font: inherit;
    text-align: left;
    cursor: pointer;
  }

  .process-toggle:hover {
    color: #0284c7;
  }

  .process-toggle:focus-visible {
    outline: 3px solid #0284c7;
    outline-offset: 3px;
  }

  .step-badge {
    display: block;
    font-size: 0.85rem;
    font-weight: 700;
    color: #0284c7;
    margin-bottom: 0.5rem;
  }

  h3 {
    margin: 0;
    font-size: 1.15rem;
  }

  .process-details {
    display: grid;
    grid-template-columns: minmax(0, 1fr) minmax(150px, 40%);
    align-items: center;
    gap: 1.25rem;
    margin-top: 1rem;
  }

  .process-details[hidden] {
    display: none;
  }

  p {
    margin: 0;
    line-height: 1.5;
  }

  .process-image {
    display: block;
    width: 100%;
    aspect-ratio: 4 / 3;
    object-fit: cover;
    border-radius: 4px;
  }

  @media (max-width: 600px) {
    .process-details {
      grid-template-columns: 1fr;
    }
  }
  /* AI-generated code ends here. */
</style>
<!-- AI-generated code starts here — tool: Copilot (GitHub Copilot SDK in VS Code).
Student prompt: Make the process tag a button that reveals its description and image when clicked. -->
<article class="process-card">
  <h3>
    <button
      class="process-toggle"
      type="button"
      aria-expanded={expanded}
      aria-controls={`process-details-${stepNumber}`}
      onclick={() => expanded = !expanded}
    >
    <span class="step-badge">Step {stepNumber}</span>
      {title}
    </button>
  </h3>
  <div id={`process-details-${stepNumber}`} class="process-details" hidden={!expanded}>
    <p>{description}</p>
    {#if imgUrl}
      <img class="process-image" src={imgUrl} alt={imageAlt}>
    {/if}
  </div>
</article>
<!-- AI-generated code ends here. -->
