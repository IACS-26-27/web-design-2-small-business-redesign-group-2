<script> 
let{
    stepNumber="01",
    title="Step Title",
    description="Step Description Goes Here",
    imgUrl=null
} =$props();
</script>
<style>
  .process-card {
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
</style>
<article class="process-card">
  <span class="step-badge">Step {stepNumber}</span>
  <h3>{title}</h3>
  <p>{description}</p>
  {#if imgUrl}
    <img src={imgUrl}>
  {/if}
</article>
