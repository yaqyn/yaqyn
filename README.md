<a href="https://yaqyn.dev/"><picture><source media="(prefers-reduced-motion: no-preference)" srcset="assets/profile/cover.svg"><img src="assets/profile/cover.webp" width="1000" alt="Visit yaqyn.dev — Engineering, design & shared knowledge"></picture></a>

# Abdulrahman M. Yaqyn

**Software Engineer & Applied AI Researcher**

I build internal business systems and customer portals, including the backend services and infrastructure they run on. My background in business sciences and accounting shapes the work: an order needs clear rules for who can move it forward, and a report needs figures that can be traced to the records behind them.

My design work spans brand strategy, visual and verbal identity, and the interfaces where people put a system to use. In applied AI research, I reproduce methods from papers, evaluate models, and build retrieval systems or assistants where the task is clear and someone can check the output. I publish case studies, open-source work, and lessons so others can see how those decisions were made and try the methods themselves.

[Contact](https://yaqyn.dev/contact/) · [yaqyn.dev](https://yaqyn.dev/)

<details>
<summary><strong>More</strong></summary>

- **Website and CV:** [yaqyn.dev](https://yaqyn.dev/) · [About](https://yaqyn.dev/about/) · [Professional background](https://yaqyn.dev/cv/) · [Download CV (PDF)](https://yaqyn.dev/downloads/Abdulrahman-M-Yaqyn-CV.pdf) · [Site directory](https://yaqyn.dev/site-pages/)
- **Work and publishing:** [Selected work](https://yaqyn.dev/work/) · [Career projects](https://yaqyn.dev/work/career/) · [Study projects](https://yaqyn.dev/work/study/) · [HyperQuote](https://yaqyn.dev/work/projects/hyperquote/) · [qvOS](https://yaqyn.dev/work/projects/qvos/) · [Articles](https://yaqyn.dev/writing/) · [Learnings](https://yaqyn.dev/academy/) · [Editorial and corrections policy](https://yaqyn.dev/editorial-policy/)
- **بالعربية:** [نبذة](https://yaqyn.dev/ar/about/) · [الخلفية المهنية](https://yaqyn.dev/ar/cv/) · [التواصل](https://yaqyn.dev/ar/contact/)
- **Contact:** [Contact page](https://yaqyn.dev/contact/) · [contact@yaqyn.dev](mailto:contact@yaqyn.dev) · [LinkedIn](https://www.linkedin.com/in/yaqyn/) · [Contra](https://yaqyndev.contra.com/) · [Telegram](https://t.me/yaqyndev) · Discord: `yaqyn`
- **Public profiles:** [GitHub (@yaqyn)](https://github.com/yaqyn) · [Yaqyn Development on GitHub](https://github.com/yaqyn-dev) · [Bluesky](https://bsky.app/profile/yaqyn.dev) · [YouTube](https://www.youtube.com/@yaqyndev) · [X](https://x.com/yaqyndev) · [Gravatar](https://gravatar.com/yaqyndev) · [Boot.dev](https://www.boot.dev/u/yaqyn) · [Patreon](https://www.patreon.com/cw/yaqyn)
- **Feeds and public data:** [Article RSS feed](https://yaqyn.dev/feed.xml) · [Site and content index](https://yaqyn.dev/llms.txt) · [Public profile data (JSON)](https://yaqyn.dev/knowledge/profile.json)

</details>

## Selected projects

<h3><picture><source media="(prefers-color-scheme: dark)" srcset="assets/profile/hyperquote-logo.png"><img src="assets/profile/hyperquote-logo-light.png" width="400" alt="HyperQuote"></picture></h3>

I designed and built HyperQuote for building-materials procurement in Egypt. A request starts with a specification and a quantity; by the time the materials reach a site, someone has priced them, checked stock, approved payment, and arranged delivery. HyperQuote connects those handoffs through a customer portal, staff workspaces, and a driver app. The public walkthrough uses fictional data; the application source is private.

[Case study](https://yaqyn.dev/work/projects/hyperquote/) · [Public showcase](https://github.com/yaqyn/HyperQuote)

<details>
<summary><strong>More about HyperQuote</strong></summary>

<h4><picture><source media="(prefers-color-scheme: dark)" srcset="assets/profile/hyperquote-logo.png"><img src="assets/profile/hyperquote-logo-light.png" width="224" alt="HyperQuote"></picture></h4>

Sales needs enough detail to price the request. Finance needs to know what it is approving, and dispatch needs to know the order is ready. The case study follows what each role can see and change as the same order moves between them.

<a href="https://yaqyn.dev/work/projects/hyperquote/"><img src="assets/profile/hyperquote.webp" width="760" alt="Illustration of cranes and material deliveries at a construction site"></a>

*Construction illustration, not a client-site photograph.*

<h5><img src="assets/profile/icons/hyperquote-docs.svg" width="21" height="21" alt=""> Docs</h5>

[Case study](https://yaqyn.dev/work/projects/hyperquote/) · [Public walkthrough and product guide](https://github.com/yaqyn/HyperQuote). The walkthrough uses fictional records; application source and deployment configuration are private.

<h5><img src="assets/profile/icons/hyperquote-features.svg" width="21" height="21" alt=""> Features</h5>

- **From a specification to a quote.** Search by specification, enter quantities, and review the project list before asking sales to price it. A previous order can become an editable draft without changing the original.
- **Lyon, the planning assistant.** The signed-in portal uses Lyon to help find materials and prepare an editable list. Customers can review and revise the list before sending a quote request.
- **Approval before preparation.** Sales manages quote revisions, inventory handles reservations, and finance approves payment before warehouse and dispatch take over.
- **Delivery verification.** Drivers see assigned work and record the site handoff against the order the customer follows in the portal.
- **Bilingual use.** The customer and driver experiences support English and Arabic. The showcase also documents light and dark themes, installable apps, and integrated help.

<h5><img src="assets/profile/icons/hyperquote-stack.svg" width="21" height="21" alt=""> Stack</h5>

- **Customer surfaces:** public catalogue and signed-in portal with a shared customer account and editable material lists.
- **Operations:** role-specific staff workspaces, order history, and a dedicated, network-connected driver app.
- **Connected services:** Lyon uses the context available to the current user; AI, phone, and email depend on their connected services. The public docs describe the components without disclosing a framework-level stack.

</details>

---

<h3><picture><source media="(prefers-color-scheme: dark)" srcset="assets/profile/qvos-logo.png"><img src="assets/profile/qvos-logo-light.png" width="218" alt="qvOS"></picture></h3>

qvOS is the open-source Arch Linux workbench I build and use for development and research. Hyprland keeps the terminal, editor, and browser within reach of the keyboard. The workbench is in active development; the case study distinguishes the daily setup from proposals for provisioning, recovery, and local model evaluation.

[Source and documentation](https://github.com/yaqyn/qvOS) · [Case study](https://yaqyn.dev/work/projects/qvos/)

<details>
<summary><strong>More about qvOS</strong></summary>

<h4><picture><source media="(prefers-color-scheme: dark)" srcset="assets/profile/qvos-logo.png"><img src="assets/profile/qvos-logo-light.png" width="136" alt="qvOS"></picture></h4>

Returning to a task should not mean rebuilding its workspace. The daily setup keeps related tools together. The studies ask what else the workspace could preserve: the versions a project depends on, the evidence needed before a rollback, and the sources used to check a model’s answer.

<a href="https://yaqyn.dev/work/projects/qvos/"><img src="assets/profile/qvos.webp" width="760" alt="A dithered monolith with birds overhead"></a>

<h5><img src="assets/profile/icons/qvos-docs.svg" width="21" height="21" alt=""> Docs</h5>

[Case study](https://yaqyn.dev/work/projects/qvos/) · [Source and documentation](https://github.com/yaqyn/qvOS) · [Installation guide](https://github.com/yaqyn/qvOS#-installation)

<h5><img src="assets/profile/icons/qvos-features.svg" width="21" height="21" alt=""> Features</h5>

- **Keyboard-driven workspaces.** Hyprland tiles the terminal beside the editor or browser and lets me switch between tasks by keyboard.
- **Installation and system controls.** The native installer handles setup. The scriptable CLI gives recurring system operations a place outside the desktop interface.
- **Workspace setup study.** Review runtime versions, dependency lockfiles, and a local database service before opening the proposed workspace.
- **Check before restoring.** The recovery study checks for the missing configuration file and identifies later changes a rollback would discard. No restore was applied in the study.
- **Source-linked research study.** Keep a source beside the assistant’s explanation so the claim can be checked without leaving the workspace.
- **Local model evaluation study.** Check citations against model outputs before comparing speed. The study shows the review process, not benchmark results.

<h5><img src="assets/profile/icons/qvos-stack.svg" width="21" height="21" alt=""> Stack</h5>

- **Workbench:** Arch Linux, Hyprland, Ghostty, Cursor, Neovim, and Lazygit.
- **Setup study:** Mise, Bun, uv, Docker Compose, and a local PostgreSQL service.
- **Evaluation study:** Herdr for parallel terminal sessions and Ollama for proposed local model runs.

</details>

<details>
<summary><strong>How I approach the work</strong></summary>

A system has to make sense to the person approving a change, the person reading a report, and the person called when a release fails. What each person needs to see guides what gets built and documented.

- **Software and backend.** Map the workflow and the rules it depends on before designing APIs and data models. Use transactions and access rules to protect changes that matter; use jobs and retries when work cannot safely finish in one request. Tests check the behavior a business depends on, so later revisions don’t silently change it.
- **Delivery and operations.** Treat deployment as part of the application. CI/CD and repeatable infrastructure make a release traceable; logs, metrics, and traces help explain what happened. Backups, restore checks, and a rollback plan give operators choices when a release goes wrong.
- **Business intelligence.** Start with the decision the report must support. Define the metric, check the records, and make the calculation traceable. SQL and an analytical model do different jobs from the dashboard that explains the result to a reader.
- **Brand and digital experience.** Start with what a business needs to communicate and who needs to understand it. Positioning, naming, and voice guide the visual identity. In the interface, hierarchy, feedback, keyboard access, and responsive behavior determine whether people can actually use what was designed.
- **Applied AI.** Separate reproducing a method or evaluating a model from putting it in an application. The research practice includes benchmarking and adaptation with LoRA and QLoRA. In document, voice, and other multimodal workflows, retrieval, reranking, tool access, and structured outputs need checks suited to the task. Forecasting and AI-assisted analytics have their own evaluation needs. Access, privacy, and human review are part of that design.

</details>

<details>
<summary><strong>Learning Journey</strong></summary>

<h3>How the work became a practice</h3>

Accounting taught me to follow a figure back to the records. Sound work taught me to listen for what a change did to the whole piece. When I moved into software, neither habit went away. They helped me see that a system has to make sense both to the people building it and to the people who rely on it.

<h4><img src="assets/profile/icons/journey-ledger.svg" width="21" height="21" alt=""> What a number means</h4>

My degree is in business sciences, with a specialization in accounting. A balance is useful because someone can trace it, ask what belongs in it, and see what changed. Studying analytics through Google, Meta, and Microsoft carried that discipline into SQL, reporting, and Power BI. Before we draw a chart, there’s a quieter question to settle: are the people reading it counting the same thing?

<p><img src="assets/profile/coursework/google.svg" width="61" alt="Google"> &nbsp; <img src="assets/profile/coursework/meta.svg" width="82" alt="Meta"> &nbsp; <img src="assets/profile/coursework/microsoft.svg" width="19" alt="Microsoft"></p>

<h4><img src="assets/profile/icons/journey-sound.svg" width="21" height="21" alt=""> How people find their way</h4>

Sound art and engineering came before much of my software work. In sound, a change that seems right in isolation can change how the rest of the piece is heard. Branding, product design, and Adobe coursework gave me another place to apply that attention. On a screen it might mean making the approved version of a quote easy to recognize, or showing someone what they can still change before they hand the work over. The underlying rules matter, but the interface is where someone has to understand them.

<p><img src="assets/profile/coursework/adobe.svg" width="72" alt="Adobe"></p>

<h4><img src="assets/profile/icons/journey-systems.svg" width="21" height="21" alt=""> Building past the first working version</h4>

I completed Boot.dev’s DevOps, Backend TypeScript, Backend Go, and Data Analyst paths. The broader coursework includes backend and database engineering from Meta, DevOps and software engineering from IBM, and cloud development from AWS and Red Hat. Small projects gave the material somewhere to go. Folio made me decide what a site generator should do with a Markdown document. Portlight gave me a service whose startup, logs, and shutdown could be checked. Readlane made failed fetches part of the design instead of a detail to ignore once the first feed loaded.

<p><img src="assets/profile/coursework/bootdev.webp" width="79" alt="Boot.dev"> &nbsp; <img src="assets/profile/coursework/ibm.svg" width="43" alt="IBM"> &nbsp; <img src="assets/profile/coursework/amazon-web-services.svg" width="32" alt="AWS"> &nbsp; <img src="assets/profile/coursework/red-hat.svg" width="72" alt="Red Hat"></p>

HyperQuote brought those decisions into a business workflow: a draft has to stay editable until approval, and the next person needs to know what was approved. qvOS puts a different set of decisions in front of me every day. A workspace has to be useful when the terminals are open and the work is moving, but also when a change breaks something and the next step isn’t obvious.

> A portfolio can show a finished screen. It takes longer to explain why a quote needs to stay editable, or why a workbench needs a way back after a change goes wrong.
>
> <sub>From the portfolio’s note to the reader</sub>

<h4><img src="assets/profile/icons/journey-research.svg" width="21" height="21" alt=""> Giving an experiment a fair test</h4>

Applied AI became a separate line of study. The coursework includes AI foundations from OpenAI, applied AI from Google, and infrastructure and operations from NVIDIA. The useful part of the experiments is learning where to look when the result disappoints. With CineSearch, we can compare what keyword and semantic retrieval brought back before blaming the model for an answer. With a local evaluation, we can read the cited passages beside the output before treating speed as the result that matters.

<p><img src="assets/profile/coursework/openai.svg" width="75" alt="OpenAI"> &nbsp; <img src="assets/profile/coursework/google.svg" width="61" alt="Google"> &nbsp; <img src="assets/profile/coursework/nvidia.svg" width="77" alt="NVIDIA"></p>

<h4><img src="assets/profile/icons/journey-open.svg" width="21" height="21" alt=""> Leaving something others can use</h4>

Open source gives someone the implementation to inspect. A case study can explain a decision even when the source has to stay private. A lesson can start earlier, before the reader knows which part of a repository to open. Each format makes a different part of the work available.

> Knowledge becomes more useful when others can build upon it.

The projects below are grouped by what they let me practice, not by completion date. The [professional background](https://yaqyn.dev/cv/) lists the coursework and records; the [articles](https://yaqyn.dev/writing/) and [Learnings](https://yaqyn.dev/academy/) are places to work through the ideas. The logos identify course authors, not employers or endorsements.

<table role="presentation">
  <tbody>
    <tr>
      <td><a href="https://github.com/yaqyn/textscope-text-analyzer"><img src="assets/profile/studies/textscope-text-analyzer.svg" width="132" height="132" alt="TextScope — Text analyzer"></a></td>
      <td><a href="https://github.com/yaqyn/orbit-asteroids-game"><img src="assets/profile/studies/orbit-asteroids-game.svg" width="132" height="132" alt="Orbit — Asteroids game"></a></td>
      <td><a href="https://github.com/yaqyn/clibble-terminal-rpg"><img src="assets/profile/studies/clibble-terminal-rpg.svg" width="132" height="132" alt="Clibble — Terminal RPG"></a></td>
      <td><a href="https://github.com/yaqyn/verdant-trials"><img src="assets/profile/studies/verdant-trials.svg" width="132" height="132" alt="Verdant Trials — Forest maze adventure"></a></td>
    </tr>
    <tr>
      <td><a href="https://github.com/yaqyn/folio-static-site"><img src="assets/profile/studies/folio-static-site.svg" width="132" height="132" alt="Folio — Static site and generator"></a></td>
      <td><a href="https://github.com/yaqyn/portlight-http-server"><img src="assets/profile/studies/portlight-http-server.svg" width="132" height="132" alt="Portlight — HTTP server"></a></td>
      <td><a href="https://github.com/yaqyn/waymark-link-shortener"><img src="assets/profile/studies/waymark-link-shortener.svg" width="132" height="132" alt="Waymark — Link shortener"></a></td>
      <td><a href="https://github.com/yaqyn/threadline-social-api"><img src="assets/profile/studies/threadline-social-api.svg" width="132" height="132" alt="Threadline — Social publishing API"></a></td>
    </tr>
    <tr>
      <td><a href="https://github.com/yaqyn/readlane-feed-reader"><img src="assets/profile/studies/readlane-feed-reader.svg" width="132" height="132" alt="Readlane — Feed reader"></a></td>
      <td><a href="https://github.com/yaqyn/sitelens-web-crawler"><img src="assets/profile/studies/sitelens-web-crawler.svg" width="132" height="132" alt="SiteLens — Web crawler"></a></td>
      <td><a href="https://github.com/yaqyn/cinesearch-rag-engine"><img src="assets/profile/studies/cinesearch-rag-engine.svg" width="132" height="132" alt="CineSearch — Movie RAG engine"></a></td>
      <td><a href="https://github.com/yaqyn/workbench-ai-agent"><img src="assets/profile/studies/workbench-ai-agent.svg" width="132" height="132" alt="Workbench — AI coding agent"></a></td>
    </tr>
  </tbody>
</table>

<details>
<summary><strong>Selected coursework and continuing study</strong></summary>

**Completed Boot.dev paths:** DevOps, Backend TypeScript, Backend Go, and Data Analyst. The remaining entries below are selected coursework, including programs studied in part. Official program titles are retained; they don’t imply completion or exam-based certification. [View the coursework and records](https://yaqyn.dev/cv/#cv-coursework).

- **Software engineering and cloud:** AWS Developer Professional Certificate (Amazon Web Services); Cloud-Native Development with OpenShift and Kubernetes Specialization (Red Hat); IBM DevOps and Software Engineering Professional Certificate (IBM); Meta Back-End Developer Professional Certificate and Meta Database Engineer Professional Certificate (Meta).
- **Data analytics and business intelligence:** Google Data Analytics Professional Certificate (Google); Meta Data Analyst Professional Certificate (Meta); Microsoft Power BI Data Analyst Professional Certificate (Microsoft).
- **AI and generative AI:** AI Foundations (OpenAI); Google AI Professional Certificate (Google); Generative AI Leader Professional Certificate (Google Cloud); Microsoft AI Business Professional AB-730 Professional Certificate (Microsoft).
- **AI infrastructure and security:** AI Infrastructure and Operations Fundamentals (NVIDIA); Cyber Security: Security of AI (Macquarie University).
- **Design and creative AI:** Adobe Graphic Designer: Design that Demands Attention Professional Certificate and Create and Enhance Visuals With AI Specialization (Adobe).

**Continuing study.** I’m working deeper into full-stack architecture and production reliability, and into the foundations, adaptation, serving, and evaluation of AI models. Rust is a separate systems-programming study, focused on ownership, lifetimes, and concurrency. [View the study roadmap](https://yaqyn.dev/cv/#cv-study).

</details>

</details>

---

## Learnings

<a href="https://yaqyn.dev/academy/"><img src="assets/profile/learnings/academy.svg" width="218" alt="Explore Learnings at yaqyn.dev"></a>

### What the finished work leaves out

A finished program is useful once you know where to look. If you’re new to the subject, it rarely tells you what to try first or how to tell whether the result is right.

That’s where Learnings starts. In Git, we can change a file, stage it, then change it again to see which version the commit records. In SQL, we can follow the matches row by row to see why a join returns more rows than expected. The point is to be able to work out what happened the next time the result surprises you.

Start with a foundation or pick up a question you’ve already met in your own work. The courses are open and self-paced. Each ends with an assessment you can use to decide which chapters to revisit.

[Explore the Learnings catalogue ↗](https://yaqyn.dev/academy/)

<details>
<summary><strong>Course catalogue</strong></summary>

<table>
  <thead><tr><th scope="col">Topic</th><th scope="col">Course</th><th scope="col">Length</th></tr></thead>
  <tbody>
    <tr><td><img src="assets/profile/learnings/python.svg" width="34" height="34" alt="Python"></td><td><a href="https://yaqyn.dev/academy/python-foundations/">Python Foundations</a><br><sub>Read, write, and debug your first Python programs.</sub></td><td>14 chapters<br>54 lessons</td></tr>
    <tr><td><img src="assets/profile/learnings/linux.svg" width="34" height="34" alt="Linux"></td><td><a href="https://yaqyn.dev/academy/linux-foundations/">Working with Linux</a><br><sub>Find your way around the command line, files, and permissions.</sub></td><td>6 chapters<br>30 lessons</td></tr>
    <tr><td><img src="assets/profile/learnings/git.svg" width="34" height="34" alt="Git"></td><td><a href="https://yaqyn.dev/academy/git-foundations/">Git: records, branches, and collaboration</a><br><sub>Record changes, follow their history, and share it with others.</sub></td><td>5 chapters<br>25 lessons</td></tr>
    <tr><td><img src="assets/profile/learnings/sqlite.svg" width="34" height="34" alt="SQLite"></td><td><a href="https://yaqyn.dev/academy/sql-foundations/">SQL foundations</a><br><sub>Read and change relational data with SQLite.</sub></td><td>7 chapters<br>18 lessons</td></tr>
    <tr><td><img src="assets/profile/learnings/c.svg" width="34" height="34" alt="C"></td><td><a href="https://yaqyn.dev/academy/c-memory-foundations/">C memory foundations</a><br><sub>Follow arrays, pointers, and the lifetime of stored values.</sub></td><td>4 chapters<br>14 lessons</td></tr>
    <tr><td><img src="assets/profile/learnings/python.svg" width="34" height="34" alt="Python"></td><td><a href="https://yaqyn.dev/academy/functional-python/">Functional Python: values, behavior, and choices</a><br><sub>Use functions to transform values, and compare that approach with loops and classes.</sub></td><td>4 chapters<br>20 lessons</td></tr>
    <tr><td><img src="assets/profile/learnings/python.svg" width="34" height="34" alt="Python"></td><td><a href="https://yaqyn.dev/academy/python-object-design/">Python Object Design</a><br><sub>Decide where state and behavior belong as a program changes.</sub></td><td>4 chapters<br>19 lessons</td></tr>
    <tr><td><img src="assets/profile/learnings/agents.svg" width="34" height="34" alt="Coding agents"></td><td><a href="https://yaqyn.dev/academy/working-with-ai-coding-agents/">Working with AI coding agents</a><br><sub>Give a coding agent a clear task, set its access, and review the proposed changes.</sub></td><td>8 chapters<br>35 lessons</td></tr>
  </tbody>
</table>

</details>

---

<details>
<summary><strong>Stack</strong></summary>

The tools below are grouped by what they help me do. A service, a report, and a design handover don’t need the same stack.

### Software and data

Python and Go for backend services and automation; JavaScript and TypeScript for interfaces; Git and GitHub for revision history and review. PostgreSQL, Supabase, and Convex support data and access patterns as needed. For reporting, SQL, Pandas, and Polars prepare records before Power BI presents the measures.

<p>
  <img src="assets/profile/stack/python.svg" width="36" height="36" alt="Python">
  <img src="assets/profile/stack/go.svg" width="36" height="36" alt="Go">
  <img src="assets/profile/stack/javascript.svg" width="36" height="36" alt="JavaScript">
  <img src="assets/profile/stack/typescript.svg" width="36" height="36" alt="TypeScript">
  <img src="assets/profile/stack/git.svg" width="36" height="36" alt="Git">
  <img src="assets/profile/stack/github.svg" width="36" height="36" alt="GitHub">
  <img src="assets/profile/stack/postgresql.svg" width="36" height="36" alt="PostgreSQL">
  <img src="assets/profile/stack/supabase.svg" width="36" height="36" alt="Supabase">
  <img src="assets/profile/stack/pandas.svg" width="36" height="36" alt="Pandas">
  <img src="assets/profile/stack/polars.svg" width="36" height="36" alt="Polars">
  <img src="assets/profile/stack/powerbi.svg" width="36" height="36" alt="Power BI">
</p>

### Applied AI and the workbench

qvOS is the environment I work in. Hugging Face is a source for datasets and evaluation material, Ollama runs models locally, and Open WebUI keeps prompts and responses together for comparison. Releases from Nous Research are reference material for reproducing methods, not a substitute for testing them against the task.

<p>
  <img src="assets/profile/stack/qvos-white.svg" width="36" height="36" alt="qvOS">
  <img src="assets/profile/stack/huggingface.svg" width="36" height="36" alt="Hugging Face">
  <img src="assets/profile/stack/ollama.svg" width="36" height="36" alt="Ollama">
  <img src="assets/profile/stack/openwebui.svg" width="36" height="36" alt="Open WebUI">
  <img src="assets/profile/stack/nous.svg" width="36" height="36" alt="Nous Research">
</p>

### Creative work and handover

Recraft for early visual directions; Adobe, GIMP, and Inkscape for production and editable artwork; Kdenlive and Blender for motion and spatial studies. Excel keeps working figures and assumptions together, and Proton Drive is used for file handover with access set for the intended recipients.

<p>
  <img src="assets/profile/stack/recraft.svg" width="36" height="36" alt="Recraft">
  <img src="assets/profile/stack/adobe.svg" width="36" height="36" alt="Adobe">
  <img src="assets/profile/stack/gimp.svg" width="36" height="36" alt="GIMP">
  <img src="assets/profile/stack/inkscape.svg" width="36" height="36" alt="Inkscape">
  <img src="assets/profile/stack/kdenlive.svg" width="36" height="36" alt="Kdenlive">
  <img src="assets/profile/stack/blender.svg" width="36" height="36" alt="Blender">
  <img src="assets/profile/stack/microsoftexcel.svg" width="36" height="36" alt="Microsoft Excel">
  <img src="assets/profile/stack/protondrive.svg" width="36" height="36" alt="Proton Drive">
</p>

### Deployment and access

Docker for consistent environments, Kubernetes where the workload calls for orchestration, AWS or Hostinger for infrastructure, and Cloudflare for routing and edge delivery. Infisical keeps application secrets separate from the codebase; Bitwarden and Proton Pass are used for credentials, with Proton for sensitive correspondence as appropriate.

<p>
  <img src="assets/profile/stack/docker.svg" width="36" height="36" alt="Docker">
  <img src="assets/profile/stack/kubernetes.svg" width="36" height="36" alt="Kubernetes">
  <img src="assets/profile/stack/aws.svg" width="36" height="36" alt="AWS">
  <img src="assets/profile/stack/hostinger.svg" width="36" height="36" alt="Hostinger">
  <img src="assets/profile/stack/cloudflare.svg" width="36" height="36" alt="Cloudflare">
  <img src="assets/profile/stack/infisical.svg" width="36" height="36" alt="Infisical">
  <img src="assets/profile/stack/bitwarden.svg" width="36" height="36" alt="Bitwarden">
  <img src="assets/profile/stack/protonpass-white.svg" width="36" height="36" alt="Proton Pass">
  <img src="assets/profile/stack/proton.svg" width="36" height="36" alt="Proton">
</p>

</details>

---

## Thank you

for taking the time to look beyond the finished screens. If something here helps you ask a better question about what you’re building, that’s a good reason to have shared it.

If you try an example and find a step that doesn’t hold up, or you’re working through a similar decision, [write to me](mailto:contact@yaqyn.dev).

**Abdulrahman M. Yaqyn** · [yaqyn.dev](https://yaqyn.dev/)
