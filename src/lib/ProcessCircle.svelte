<script>
// AI-generated code starts here — tool: Copilot (GitHub Copilot SDK in VS Code).
// Student prompt: Implement the earlier suggestions for process photos and card layout.
let {
    stepNumber="01",
    title="Step Title",
    description="Step Description Goes Here",
    imgUrl=null,
    imageAlt=""
} = $props();
// AI-generated code ends here.
</script>
<style>
  /* AI-generated code starts here — tool: Copilot (GitHub Copilot SDK in VS Code).
  Student prompt: Implement the earlier suggestions for process photos and card layout. */
  .process-card {
    display: grid;
    grid-template-columns: minmax(0, 1fr) minmax(150px, 40%);
    align-items: center;
    gap: 1.25rem;
    border: 1px solid #d0d7de;
    border-radius: 8px;
    padding: 1.25rem;
    background-color: #f8fafc;
  }

  .step-badge {
    display: inline-block;
    font-size: 0.85rem;
    font-weight: 700;
    color: #0284c7;
    margin-bottom: 0.5rem;
  }

  h3 {
    margin: 0 0 0.5rem 0;
    font-size: 1.15rem;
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
    .process-card {
      grid-template-columns: 1fr;
    }
  }
  /* AI-generated code ends here. */
</style>
<!-- AI-generated code starts here — tool: Copilot (GitHub Copilot SDK in VS Code).
Student prompt: Implement the earlier suggestions for process photos and card layout. -->
<article class="process-card">
  <div>
    <span class="step-badge">Step {stepNumber}</span>
    <h3>{title}</h3>
    <p>{description}</p>
  </div>
  {#if imgUrl}
    <img class="process-image" src={imgUrl} alt={imageAlt}>
  {/if}
</article>
<!-- AI-generated code ends here. -->
