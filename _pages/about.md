---
layout: splash
permalink: /
title: "Farid Ariai"
description: "Farid Ariai is a PhD candidate at The University of Queensland working on information retrieval, language model evaluation and reasoning with evidence."
redirect_from:
  - /about/
  - /about.html
---

<div class="profile-page">
  <header class="home-intro">
    <img src="{{ site.author.avatar | prepend: '/images/' | relative_url }}" alt="Farid Ariai" width="600" height="800" fetchpriority="high">
    <div class="home-identity">
      <h1>{{ site.author.name }}</h1>
      <p>PhD candidate in Data Science<br><a href="https://www.uq.edu.au/">The University of Queensland</a></p>
    </div>
    <p class="profile-lead">I build information retrieval systems and evaluate large language models. I want to understand how these models reason with the evidence they find.</p>
    <nav class="profile-links" aria-label="Contact and academic profiles">
      <a href="mailto:{{ site.author.email }}"><i class="fas fa-envelope fa-fw" aria-hidden="true"></i>Email</a>
      <a href="{{ site.author.googlescholar | escape }}"><i class="fab fa-google-scholar fa-fw" aria-hidden="true"></i>Google Scholar</a>
      <a href="{{ site.author.orcid }}"><i class="fab fa-orcid fa-fw" aria-hidden="true"></i>ORCID</a>
      <a href="https://github.com/{{ site.author.github }}"><i class="fab fa-github fa-fw" aria-hidden="true"></i>GitHub</a>
      <a href="https://www.linkedin.com/in/{{ site.author.linkedin }}"><i class="fab fa-linkedin fa-fw" aria-hidden="true"></i>LinkedIn</a>
      <a href="{{ '/files/Farid_Ariai_CV.pdf' | relative_url }}"><i class="fas fa-file-pdf fa-fw" aria-hidden="true"></i>CV (PDF)</a>
    </nav>
  </header>

  <div class="profile-body" markdown="1">
## Research interests

My research interests span information retrieval, knowledge representation and language model reasoning. I am particularly interested in how **agentic and multimodal AI systems** decide when to seek additional information, select tools and reconcile conflicting evidence across text, images and knowledge graphs.

A central question for me is how to determine whether a model’s conclusions depend on the evidence it retrieves. I aim to develop and release open benchmarks that distinguish retrieval errors from reasoning errors and reveal how fine-tuning and quantisation affect both.

## My doctoral research

My PhD focuses on natural language processing in law. Legal questions make the distinction between retrieval and reasoning particularly clear. A model can find the right statute and still overlook an exception that changes the answer.

I co-developed a [retrieval system based on legal knowledge graphs]({{ '/research/#legal-rag' | relative_url }}). Across more than 5,600 bar exam and housing law questions, I compared it with keyword and dense retrieval. I measured how often each method found the cited evidence and how often the models answered correctly.

I also investigate how training and inference affect individual decisions. I am testing whether [teaching models to recognise legal entities]({{ '/research/#mjl-ner' | relative_url }}) helps them classify legislation and select judicial holdings. In a separate [study of quantisation]({{ '/research/#legal-quantisation' | relative_url }}), I tracked answer changes across 48 model checkpoints, including switches between wrong answers that leave accuracy unchanged.

My [survey in *ACM Computing Surveys*](https://doi.org/10.1145/3777009), co-authored with my supervisors [Joel Mackenzie](https://jmmackenzie.io) and [Gianluca Demartini](https://www.gianlucademartini.net), reviews tasks, datasets and models in legal NLP.

## AI in public life and education

As part of the [Digital Deliberative Democracy project](https://d3-project.ch), I built an AI assistant for Swiss public consultations. I now study how participants use it as they discuss proposals and draft responses together. At UQ, I tutor [Python programming](https://programs-courses.uq.edu.au/course.html?course_code=CSSE7030) and develop tools for comparing AI feedback on student code with human markers’ judgements.

[All research projects]({{ '/research/' | relative_url }}) · [Publications]({{ '/publications/' | relative_url }}) · [Education and experience]({{ '/cv/' | relative_url }})
  </div>
</div>
