## Max Donets: CRA readiness & DevSecOps

I build pipelines where green means it works, and that write the release evidence the EU Cyber Resilience Act asks for: an SBOM bound to each release, a vulnerability workflow, a reporting playbook.

Backend since 2012, most of it in regulated healthcare IT. As an employee I moved a team from Jenkins to GitLab CI (merge-request pipelines ~15 min → ~5), set up docs-as-code release documentation built in the pipeline, put security and licence scans on every change, and built a multi-stage vulnerability bot where a developer reviews and finishes every fix.

### Public work

**[the-prompt-pipeline](https://github.com/maksym-donets/the-prompt-pipeline)**: a chain of AI agents that wrote, scored, translated and typeset a 29-chapter novel. Every step is scored before the next one starts, and the `evidence/` folder includes an audit of where the output fell short.

**[audiobook-gen](https://github.com/maksym-donets/audiobook-gen)**: EPUB, PDF or text into ACX-compliant audiobooks on open-weight TTS. 8.3× realtime on an M1 GPU, 3.5× on CPU alone; no cloud, no per-character billing.

### Stack

GitLab CI · GitHub Action · Docker · Helm · Argo CD · Kubernetes · SonarQube · dependency, container and licence scanning · Java · Spring Boot · Postgres · Apache AEG · Python · LLMs · pgvector & Qdrant · n8n · Cloudflare · Hetzner · DeflectDojo · ArgoCD · OWASP

Free 15-minute call: [valorhub.eu](https://valorhub.eu) · [LinkedIn](https://www.linkedin.com/in/maksymdonets)
