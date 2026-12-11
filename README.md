<a href="https://yaqyn.dev/"><picture><source media="(prefers-reduced-motion: no-preference)" srcset="assets/profile/cover.svg"><img src="assets/profile/cover.webp" width="1000" alt="Visit yaqyn.dev — Engineering, design & shared knowledge"></picture></a>

# Abdulrahman M. Yaqyn

**Software & Systems Architect | Digital Transformation & Applied AI**

Since 2025, I’ve served as Head of Engineering & Digital Transformation at ModernGroup, a construction and contracting business that also works in architectural design and building materials procurement. I take hands-on responsibility from requirements through implementation. That includes HyperQuote’s procurement platform and ModernGroup’s bilingual corporate site, which connects seven service disciplines and a filterable project portfolio to structured inquiries.

Accounting shapes how I model transactions and approvals. Brand strategy and interface design shape how people use the result. I share the work others can learn from through open-source projects, technical articles, and Academy courses.

[Contact](https://yaqyn.dev/contact/) · [yaqyn.dev](https://yaqyn.dev/)

<details>
<summary><strong>More</strong></summary>

- **Website and CV:** [yaqyn.dev](https://yaqyn.dev/) · [About](https://yaqyn.dev/about/) · [Professional background](https://yaqyn.dev/cv/) · [Download CV (PDF)](https://yaqyn.dev/downloads/Abdulrahman-M-Yaqyn-CV.pdf) · [Site directory](https://yaqyn.dev/site-pages/)
- **Work and publishing:** [Selected work](https://yaqyn.dev/work/) · [Career projects](https://yaqyn.dev/work/career/) · [Study projects](https://yaqyn.dev/work/study/) · [HyperQuote](https://yaqyn.dev/work/projects/hyperquote/) · [qvOS](https://yaqyn.dev/work/projects/qvos/) · [Articles](https://yaqyn.dev/writing/) · [Academy](https://yaqyn.dev/academy/) · [Editorial and corrections policy](https://yaqyn.dev/editorial-policy/)
- **بالعربية:** [نبذة](https://yaqyn.dev/ar/about/) · [الخلفية المهنية](https://yaqyn.dev/ar/cv/) · [التواصل](https://yaqyn.dev/ar/contact/)
- **Contact:** [Contact page](https://yaqyn.dev/contact/) · [contact@yaqyn.dev](mailto:contact@yaqyn.dev) · [LinkedIn](https://www.linkedin.com/in/yaqyn/) · [Contra](https://yaqyndev.contra.com/) · [Telegram](https://t.me/yaqyndev) · Discord: `yaqyn`
- **Public profiles:** [GitHub (@yaqyn)](https://github.com/yaqyn) · [Yaqyn Development on GitHub](https://github.com/yaqyn-dev) · [Bluesky](https://bsky.app/profile/yaqyn.dev) · [YouTube](https://www.youtube.com/@yaqyndev) · [X](https://x.com/yaqyndev) · [Gravatar](https://gravatar.com/yaqyndev) · [Boot.dev](https://www.boot.dev/u/yaqyn) · [Patreon](https://www.patreon.com/cw/yaqyn)
- **Feeds and public data:** [Article RSS feed](https://yaqyn.dev/feed.xml) · [Site and content index](https://yaqyn.dev/llms.txt) · [Public profile data (JSON)](https://yaqyn.dev/knowledge/profile.json)

</details>

## Selected projects

![Stippled silver-gray architectural model on a near-black background](assets/profile/selected-projects-cover.webp)

<h3><a href="https://yaqyn.dev/work/projects/hyperquote/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/profile/hyperquote-logo.png"><img src="assets/profile/hyperquote-logo-light.png" width="400" alt="HyperQuote"></picture></a></h3>

I designed and built HyperQuote at ModernGroup. It grew out of the company’s own sourcing needs and was designed to serve other construction companies and customers. Four applications cover that work: a commercial website, a customer portal, an internal operations platform, and a driver app. The public walkthrough uses fictional records.

[Case study](https://yaqyn.dev/work/projects/hyperquote/) · [Public showcase](https://github.com/yaqyn/HyperQuote)

<details>
<summary><strong>More about HyperQuote</strong></summary>

<h4><a href="https://yaqyn.dev/work/projects/hyperquote/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/profile/hyperquote-logo.png"><img src="assets/profile/hyperquote-logo-light.png" width="224" alt="HyperQuote"></picture></a></h4>

A quote revision, a stock reservation, and a delivery confirmation belong to the same order, but they don’t give everyone permission to edit it. The case study follows what each role can see and change as responsibility passes from one workspace to the next.

<a href="https://yaqyn.dev/work/projects/hyperquote/"><img src="assets/profile/hyperquote.webp" width="760" alt="Illustration of cranes and material deliveries at a construction site"></a>

*Construction illustration, not a client-site photograph.*

<h5><a href="https://yaqyn.dev/work/projects/hyperquote/#showcase"><img src="assets/profile/icons/hyperquote-docs.svg" width="21" height="21" alt=""> Docs</a></h5>

[Case study](https://yaqyn.dev/work/projects/hyperquote/) · [Public walkthrough and product guide](https://github.com/yaqyn/HyperQuote). The walkthrough uses fictional records; application source and deployment configuration are private.

<h5><a href="https://yaqyn.dev/work/projects/hyperquote/#access"><img src="assets/profile/icons/hyperquote-features.svg" width="21" height="21" alt=""> Features</a></h5>

- **From a specification to a quote.** Search by specification, enter quantities, and review the project list before asking sales to price it. A previous order can become an editable draft without changing the original.
- **Lyon, the planning assistant.** Lyon calls catalog search tools and returns a validated, editable material list. The signed-in portal supplies account context; the customer reviews the draft and decides whether to submit it.
- **Approval before preparation.** Sales manages quote revisions, inventory handles reservations, and finance approves payment before warehouse and dispatch take over.
- **Delivery verification.** Drivers see assigned work and record the site handoff against the order the customer follows in the portal.
- **Bilingual use.** The customer and driver experiences support English and Arabic. The showcase also documents light and dark themes, installable apps, and integrated help.

<h5><a href="https://yaqyn.dev/work/projects/hyperquote/#platform"><img src="assets/profile/icons/hyperquote-stack.svg" width="21" height="21" alt=""> Stack</a></h5>

- **Applications:** A TypeScript monorepo shares packages across the four applications. TanStack Start server functions validate requests before calling database workflows.
- **Data and access:** PostgreSQL on Supabase stores procurement records. Session authentication, role checks, and row-level policies scope access to a customer account, a staff role, or a driver assignment.
- **Delivery:** Cloudflare Workers deployment is configured, and GitHub Actions runs type checks and automated tests. Application source and deployment configuration remain private.

</details>

---

<h3><a href="https://yaqyn.dev/work/projects/qvos/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/profile/qvos-logo.png"><img src="assets/profile/qvos-logo-light.png" width="218" alt="qvOS"></picture></a></h3>

qvOS is the open-source Arch Linux environment I engineer and use for daily development and research. I built it to keep the same keyboard-driven Hyprland workflow through setup, updates, and recovery. The distribution is in active development.

[Source and documentation](https://github.com/yaqyn/qvOS) · [Case study](https://yaqyn.dev/work/projects/qvos/)

<details>
<summary><strong>More about qvOS</strong></summary>

<h4><a href="https://yaqyn.dev/work/projects/qvos/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/profile/qvos-logo.png"><img src="assets/profile/qvos-logo-light.png" width="136" alt="qvOS"></picture></a></h4>

The installer and system CLI handle setup and maintenance outside the desktop interface. The case study also explores what it would take to make development workspaces repeatable and local model evaluations reviewable. Those studies are distinct from the tools already in the source tree.

<a href="https://yaqyn.dev/work/projects/qvos/"><img src="assets/profile/qvos.webp" width="760" alt="A dithered monolith with birds overhead"></a>

<h5><a href="https://yaqyn.dev/work/projects/qvos/#open-source"><img src="assets/profile/icons/qvos-docs.svg" width="21" height="21" alt=""> Docs</a></h5>

[Case study](https://yaqyn.dev/work/projects/qvos/) · [Source and documentation](https://github.com/yaqyn/qvOS) · [Installation guide](https://github.com/yaqyn/qvOS#-installation)

<h5><a href="https://yaqyn.dev/work/projects/qvos/#desktop"><img src="assets/profile/icons/qvos-features.svg" width="21" height="21" alt=""> Features</a></h5>

- **Keyboard-driven workspaces.** Hyprland tiles the terminal beside the editor or browser and lets me switch between tasks by keyboard.
- **Installation and system controls.** A Go terminal installer and Bash system CLI handle setup and maintenance. The ISO build pins the source commit, and package updates are signed.
- **Workspace setup study.** Review runtime versions, dependency lockfiles, and a local database service before opening the proposed workspace.
- **Check before restoring.** qvOS integrates encrypted Btrfs installation, Snapper snapshots, and Limine boot recovery. The separate recovery study shows how to check what a rollback would discard; it does not report a completed restore.
- **Source-linked research study.** Keep a source beside the assistant’s explanation so the claim can be checked without leaving the workspace.
- **Local model evaluation study.** Check citations against model outputs before comparing speed. The study shows the review process, not benchmark results.

<h5><a href="https://yaqyn.dev/work/projects/qvos/#stack"><img src="assets/profile/icons/qvos-stack.svg" width="21" height="21" alt=""> Stack</a></h5>

- **Workbench:** Arch Linux and Hyprland, with selected Omarchy foundations. Go and Bash power the installer and CLI; Btrfs, Snapper, and Limine support recovery.
- **Setup study:** Mise, Bun, uv, Docker Compose, and a local PostgreSQL service.
- **Evaluation study:** Herdr for parallel terminal sessions and Ollama for proposed local model runs.

</details>

---

<section>

## Learning Journey

![Stippled silver-gray trail winding up a mountain ridge on a near-black background](assets/profile/learning-journey-cover.webp)

The work starts with what someone needs to do and where the process can go wrong. Those details shape the rules the software enforces and what the interface makes visible. They also give us something concrete to test before a release.

<details>
<summary><strong>How I approach the work &amp; Stack</strong></summary>

### How I approach the work

A system has to make sense to the person approving a change, the person reading a report, and the person called when a release fails. What each person needs to see guides what gets built and documented.

- **Software and backend.** Map the workflow and the rules it depends on before designing APIs and data models. Use transactions and access rules to protect changes that matter; use jobs and retries when work cannot safely finish in one request. Tests check the behavior a business depends on, so later revisions don’t silently change it.
- **Delivery and operations.** Treat deployment as part of the application. CI/CD and repeatable infrastructure make a release traceable; logs, metrics, and traces help explain what happened. Backups, restore checks, and a rollback plan give operators choices when a release goes wrong.
- **Business intelligence.** Start with the decision the report must support. Define the metric, check the records, and make the calculation traceable. SQL and an analytical model do different jobs from the dashboard that explains the result to a reader.
- **Brand and digital experience.** Start with what a business needs to communicate and who needs to understand it. Positioning, naming, and voice guide the visual identity. In the interface, hierarchy, feedback, keyboard access, and responsive behavior determine whether people can actually use what was designed.
- **Applied AI.** Define what the model can read, which tools it can call, and where a person must review the result. Lyon applies that approach to procurement drafts. CineSearch, a guided-project extension, combines keyword and semantic retrieval with reranking and includes a small precision and recall harness.


### Tools by practice

A service, a report, and a design handover don’t need the same stack.

### Software and data

Python and Go support backend work and automation; JavaScript and TypeScript cover interfaces and server code. Git and GitHub keep changes reviewable. PostgreSQL and Supabase support application data and access, while SQL, Pandas, and Polars prepare records for reporting in Power BI.

<p>
  <a href="https://www.python.org/"><img src="assets/profile/stack/python.svg" width="36" height="36" alt="Python"></a>
  <a href="https://go.dev/"><img src="assets/profile/stack/go.svg" width="36" height="36" alt="Go"></a>
  <a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript"><img src="assets/profile/stack/javascript.svg" width="36" height="36" alt="JavaScript"></a>
  <a href="https://www.typescriptlang.org/"><img src="assets/profile/stack/typescript.svg" width="36" height="36" alt="TypeScript"></a>
  <a href="https://git-scm.com/"><img src="assets/profile/stack/git.svg" width="36" height="36" alt="Git"></a>
  <a href="https://github.com/"><img src="assets/profile/stack/github.svg" width="36" height="36" alt="GitHub"></a>
  <a href="https://www.postgresql.org/"><img src="assets/profile/stack/postgresql.svg" width="36" height="36" alt="PostgreSQL"></a>
  <a href="https://supabase.com/"><img src="assets/profile/stack/supabase.svg" width="36" height="36" alt="Supabase"></a>
  <a href="https://pandas.pydata.org/"><img src="assets/profile/stack/pandas.svg" width="36" height="36" alt="Pandas"></a>
  <a href="https://pola.rs/"><img src="assets/profile/stack/polars.svg" width="36" height="36" alt="Polars"></a>
  <a href="https://www.microsoft.com/en-us/power-platform/products/power-bi"><img src="assets/profile/stack/powerbi.svg" width="36" height="36" alt="Power BI"></a>
</p>

### Applied AI and the workbench

qvOS is the daily workbench. Hugging Face and Nous Research are references for models and datasets. Ollama runs models locally, and Open WebUI gives me an interface to try prompts and compare responses.

<p>
  <a href="https://github.com/yaqyn/qvOS"><img src="assets/profile/stack/qvos-white.svg" width="36" height="36" alt="qvOS"></a>
  <a href="https://huggingface.co/"><img src="assets/profile/stack/huggingface.svg" width="36" height="36" alt="Hugging Face"></a>
  <a href="https://ollama.com/"><img src="assets/profile/stack/ollama.svg" width="36" height="36" alt="Ollama"></a>
  <a href="https://openwebui.com/"><img src="assets/profile/stack/openwebui.svg" width="36" height="36" alt="Open WebUI"></a>
  <a href="https://nousresearch.com/"><img src="assets/profile/stack/nous.svg" width="36" height="36" alt="Nous Research"></a>
</p>

### Creative work and handover

Recraft for early visual directions; Adobe, GIMP, and Inkscape for production and editable artwork; Kdenlive and Blender for motion and spatial studies. Excel keeps working figures and assumptions together, and Proton Drive is used for file handover with access set for the intended recipients.

<p>
  <a href="https://www.recraft.ai/"><img src="assets/profile/stack/recraft.svg" width="36" height="36" alt="Recraft"></a>
  <a href="https://www.adobe.com/"><img src="assets/profile/stack/adobe.svg" width="36" height="36" alt="Adobe"></a>
  <a href="https://www.gimp.org/"><img src="assets/profile/stack/gimp.svg" width="36" height="36" alt="GIMP"></a>
  <a href="https://inkscape.org/"><img src="assets/profile/stack/inkscape.svg" width="36" height="36" alt="Inkscape"></a>
  <a href="https://kdenlive.org/"><img src="assets/profile/stack/kdenlive.svg" width="36" height="36" alt="Kdenlive"></a>
  <a href="https://www.blender.org/"><img src="assets/profile/stack/blender.svg" width="36" height="36" alt="Blender"></a>
  <a href="https://www.microsoft.com/en-us/microsoft-365/excel"><img src="assets/profile/stack/microsoftexcel.svg" width="36" height="36" alt="Microsoft Excel"></a>
  <a href="https://proton.me/drive"><img src="assets/profile/stack/protondrive.svg" width="36" height="36" alt="Proton Drive"></a>
</p>

### Deployment and access

Docker for consistent environments, Kubernetes where the workload calls for orchestration, AWS or Hostinger for infrastructure, and Cloudflare for routing and edge delivery. Infisical keeps application secrets separate from the codebase; Bitwarden and Proton Pass are used for credentials, with Proton for sensitive correspondence as appropriate.

<p>
  <a href="https://www.docker.com/"><img src="assets/profile/stack/docker.svg" width="36" height="36" alt="Docker"></a>
  <a href="https://kubernetes.io/"><img src="assets/profile/stack/kubernetes.svg" width="36" height="36" alt="Kubernetes"></a>
  <a href="https://aws.amazon.com/"><img src="assets/profile/stack/aws.svg" width="36" height="36" alt="AWS"></a>
  <a href="https://www.hostinger.com/"><img src="assets/profile/stack/hostinger.svg" width="36" height="36" alt="Hostinger"></a>
  <a href="https://www.cloudflare.com/"><img src="assets/profile/stack/cloudflare.svg" width="36" height="36" alt="Cloudflare"></a>
  <a href="https://infisical.com/"><img src="assets/profile/stack/infisical.svg" width="36" height="36" alt="Infisical"></a>
  <a href="https://bitwarden.com/"><img src="assets/profile/stack/bitwarden.svg" width="36" height="36" alt="Bitwarden"></a>
  <a href="https://proton.me/pass"><img src="assets/profile/stack/protonpass-white.svg" width="36" height="36" alt="Proton Pass"></a>
  <a href="https://proton.me/"><img src="assets/profile/stack/proton.svg" width="36" height="36" alt="Proton"></a>
</p>

</details>

I studied business sciences with a specialization in accounting at Akhbar Al Yom Academy (2021–2025), earning an Excellent final-year grade. Accounting gave me a reason to trace a report back to its records; backend and DevOps coursework taught me to follow a service past the point where it runs on my machine. The records below are grouped by subject rather than date.

<details>
<summary><strong>Certificates</strong></summary>

#### Completed Boot.dev learning paths

Boot.dev gave my study a structure. Backend TypeScript and Backend Go let me work through similar problems in two languages. DevOps took the work beyond getting a program to run; Data Analyst brought my accounting background back into the picture. I completed all four paths on 2 November 2026.

- **DevOps** · [Certificate](https://www.boot.dev/certificates/20fb86ff-688f-40ac-90db-5523f2e7dd16)
- **Backend TypeScript** · [Certificate](https://www.boot.dev/certificates/d031a0aa-3fb6-46f6-a544-f76816e3f130)
- **Backend Go** · [Certificate](https://www.boot.dev/certificates/ec115074-c6ee-4b37-87ac-d4e2d4478460)
- **Data Analyst** · [Certificate](https://www.boot.dev/certificates/d1c094c7-64ed-4a07-9f5e-874903be2fd2)

#### Selected coursework

I used coursework from several providers to go deeper where the projects raised questions: how to model data, deploy a service, or decide whether a model’s answer is useful. The [CV](https://yaqyn.dev/cv/#cv-coursework) brings these records together.

**Software engineering and cloud**

- **AWS Developer Professional Certificate** · Amazon Web Services · [View record](https://www.coursera.org/account/accomplishments/specialization/ZULD9ESYZX7M)
- **Cloud-Native Development with OpenShift and Kubernetes Specialization** · Red Hat · [View record](https://www.coursera.org/account/accomplishments/specialization/8DMD4Z3JGLRN)
- **IBM DevOps and Software Engineering Professional Certificate** · IBM · [View record](https://www.coursera.org/account/accomplishments/specialization/FFWMWNI7DYDR)
- **Meta Back-End Developer Professional Certificate** · Meta · [View record](https://www.coursera.org/account/accomplishments/specialization/V6UPE8WWW5C2)
- **Meta Database Engineer Professional Certificate** · Meta · [View record](https://www.coursera.org/account/accomplishments/specialization/RQ7PT7XK2OW9)

**Data analytics and business intelligence**

- **Google Data Analytics Professional Certificate** · Google · [View record](https://www.coursera.org/account/accomplishments/specialization/1PZAULSE7FGL)
- **Meta Data Analyst Professional Certificate** · Meta · [View record](https://www.coursera.org/account/accomplishments/specialization/VR533FXDM5KU)
- **Microsoft Power BI Data Analyst Professional Certificate** · Microsoft · [View record](https://www.coursera.org/account/accomplishments/specialization/IGT6WXAV9ZBM)

**AI and generative AI**

- **AI Foundations** · OpenAI · [Course page](https://academy.openai.com/public/courses/ai-foundations-dnq5w)
- **Google AI Professional Certificate** · Google · [View record](https://www.coursera.org/account/accomplishments/specialization/EBGI2EF5PPQI)
- **Generative AI Leader Professional Certificate** · Google Cloud · [View record](https://www.coursera.org/account/accomplishments/specialization/OQLFOFT4S6U5)
- **Microsoft AI Business Professional AB-730 Professional Certificate** · Microsoft · [View record](https://www.coursera.org/account/accomplishments/specialization/4AQD1VI4YVT0)
- **Claude Code in Action** · Anthropic · [Certificate](https://www.coursera.org/account/accomplishments/verify/NUT51ZU5N3L2)
- **Gemini for Developers** · Google DeepMind · [Certificate](https://www.coursera.org/account/accomplishments/specialization/00T6XZZGKFIR)

**AI infrastructure and security**

- **AI Infrastructure and Operations Fundamentals** · NVIDIA · [Certificate](https://www.coursera.org/account/accomplishments/verify/3Q0TQX9FNUXH)
- **Cyber Security: Security of AI** · Macquarie University · [Certificate](https://www.coursera.org/account/accomplishments/verify/ZAQ15Z3YBRZU)

**Design and creative AI**

- **Adobe Graphic Designer: Design that Demands Attention Professional Certificate** · Adobe · [View record](https://www.coursera.org/account/accomplishments/specialization/IKO27HPFCA0U)
- **Create and Enhance Visuals With AI Specialization** · Adobe · [View record](https://www.coursera.org/account/accomplishments/specialization/LSCBE8QRF5YW)

<p align="center">
  <a href="https://www.boot.dev/u/yaqyn"><img src="assets/profile/coursework-white/bootdev.svg" width="104" height="38" alt="Boot.dev"></a>
  <a href="https://www.coursera.org/account/accomplishments/specialization/ZULD9ESYZX7M"><img src="assets/profile/coursework-white/amazon-web-services.svg" width="104" height="38" alt="Amazon Web Services"></a>
  <a href="https://www.coursera.org/account/accomplishments/specialization/8DMD4Z3JGLRN"><img src="assets/profile/coursework-white/red-hat.svg" width="104" height="38" alt="Red Hat"></a>
  <a href="https://www.coursera.org/account/accomplishments/specialization/FFWMWNI7DYDR"><img src="assets/profile/coursework-white/ibm.svg" width="104" height="38" alt="IBM"></a>
  <a href="https://www.coursera.org/account/accomplishments/specialization/V6UPE8WWW5C2"><img src="assets/profile/coursework-white/meta.svg" width="104" height="38" alt="Meta"></a>
  <a href="https://www.coursera.org/account/accomplishments/specialization/1PZAULSE7FGL"><img src="assets/profile/coursework-white/google.svg" width="104" height="38" alt="Google"></a>
  <a href="https://www.coursera.org/account/accomplishments/specialization/IGT6WXAV9ZBM"><img src="assets/profile/coursework-white/microsoft.svg" width="104" height="38" alt="Microsoft"></a>
  <a href="https://academy.openai.com/public/courses/ai-foundations-dnq5w"><img src="assets/profile/coursework-white/openai.svg" width="104" height="38" alt="OpenAI"></a>
  <a href="https://www.coursera.org/account/accomplishments/specialization/OQLFOFT4S6U5"><img src="assets/profile/coursework-white/google-cloud.svg" width="104" height="38" alt="Google Cloud"></a>
  <a href="https://www.coursera.org/account/accomplishments/verify/3Q0TQX9FNUXH"><img src="assets/profile/coursework-white/nvidia.svg" width="104" height="38" alt="NVIDIA"></a>
  <a href="https://www.coursera.org/account/accomplishments/verify/ZAQ15Z3YBRZU"><img src="assets/profile/coursework-white/macquarie-university.svg" width="104" height="38" alt="Macquarie University"></a>
  <a href="https://www.coursera.org/account/accomplishments/specialization/IKO27HPFCA0U"><img src="assets/profile/coursework-white/adobe.svg" width="104" height="38" alt="Adobe"></a>
  <a href="https://www.coursera.org/account/accomplishments/verify/NUT51ZU5N3L2"><img src="assets/profile/coursework-white/anthropic.svg" width="104" height="38" alt="Anthropic"></a>
  <a href="https://www.coursera.org/account/accomplishments/specialization/00T6XZZGKFIR"><img src="assets/profile/coursework-white/google-deepmind.svg" width="104" height="38" alt="Google DeepMind"></a>
</p>

</details>

**Continuing study.** I’m working deeper into full-stack architecture and production reliability, and into the foundations, adaptation, serving, and evaluation of AI models. Rust is a separate systems-programming study, focused on ownership, lifetimes, and concurrency. [View the study roadmap](https://yaqyn.dev/cv/#cv-study).

<p align="center"><em>Knowledge becomes more useful when others can build upon it.</em></p>

<details>
<summary><strong>Projects built along the way</strong></summary>

This collection follows practical work in application development, web services, data processing, and retrieval. It includes guided builds and extensions. Each card links to the source and its project notes.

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

</details>

</section>

---

## Academy

![Stippled silver-gray open book on a near-black background](assets/profile/academy-cover.webp)

### What the finished work leaves out

A finished program is useful once you know where to look. If you’re new to the subject, it rarely tells you what to try first or how to tell whether the result is right.

That’s where Academy starts. In Git, we can change a file, stage it, then change it again to see which version the commit records. In SQL, we can follow the matches row by row to see why a join returns more rows than expected. The point is to be able to work out what happened the next time the result surprises you.

Start with a foundation or pick up a question you’ve already met in your own work. The courses are open and self-paced. Each ends with an assessment you can use to decide which chapters to revisit.

[Explore the Academy catalogue ↗](https://yaqyn.dev/academy/)

<details>
<summary><strong>Course catalogue</strong></summary>

<table>
  <thead><tr><th scope="col">Topic</th><th scope="col">Course</th><th scope="col">Length</th></tr></thead>
  <tbody>
    <tr><td><a href="https://yaqyn.dev/academy/python-foundations/"><img src="assets/profile/learnings/python.svg" width="34" height="34" alt="Python Foundations"></a></td><td><a href="https://yaqyn.dev/academy/python-foundations/">Python Foundations</a><br><sub>Read, write, and debug your first Python programs.</sub></td><td>14 chapters<br>54 lessons</td></tr>
    <tr><td><a href="https://yaqyn.dev/academy/linux-foundations/"><img src="assets/profile/learnings/linux.svg" width="34" height="34" alt="Working with Linux"></a></td><td><a href="https://yaqyn.dev/academy/linux-foundations/">Working with Linux</a><br><sub>Find your way around the command line, files, and permissions.</sub></td><td>6 chapters<br>30 lessons</td></tr>
    <tr><td><a href="https://yaqyn.dev/academy/git-foundations/"><img src="assets/profile/learnings/git.svg" width="34" height="34" alt="Git: records, branches, and collaboration"></a></td><td><a href="https://yaqyn.dev/academy/git-foundations/">Git: records, branches, and collaboration</a><br><sub>Record changes, follow their history, and share it with others.</sub></td><td>5 chapters<br>25 lessons</td></tr>
    <tr><td><a href="https://yaqyn.dev/academy/sql-foundations/"><img src="assets/profile/learnings/sqlite.svg" width="34" height="34" alt="SQL foundations"></a></td><td><a href="https://yaqyn.dev/academy/sql-foundations/">SQL foundations</a><br><sub>Read and change relational data with SQLite.</sub></td><td>7 chapters<br>18 lessons</td></tr>
    <tr><td><a href="https://yaqyn.dev/academy/c-memory-foundations/"><img src="assets/profile/learnings/c.svg" width="34" height="34" alt="C memory foundations"></a></td><td><a href="https://yaqyn.dev/academy/c-memory-foundations/">C memory foundations</a><br><sub>Follow arrays, pointers, and the lifetime of stored values.</sub></td><td>4 chapters<br>14 lessons</td></tr>
    <tr><td><a href="https://yaqyn.dev/academy/functional-python/"><img src="assets/profile/learnings/python.svg" width="34" height="34" alt="Functional Python: values, behavior, and choices"></a></td><td><a href="https://yaqyn.dev/academy/functional-python/">Functional Python: values, behavior, and choices</a><br><sub>Use functions to transform values, and compare that approach with loops and classes.</sub></td><td>4 chapters<br>20 lessons</td></tr>
    <tr><td><a href="https://yaqyn.dev/academy/python-object-design/"><img src="assets/profile/learnings/python.svg" width="34" height="34" alt="Python Object Design"></a></td><td><a href="https://yaqyn.dev/academy/python-object-design/">Python Object Design</a><br><sub>Decide where state and behavior belong as a program changes.</sub></td><td>4 chapters<br>19 lessons</td></tr>
    <tr><td><a href="https://yaqyn.dev/academy/working-with-ai-coding-agents/"><img src="assets/profile/learnings/agents.svg" width="34" height="34" alt="Working with AI coding agents"></a></td><td><a href="https://yaqyn.dev/academy/working-with-ai-coding-agents/">Working with AI coding agents</a><br><sub>Give a coding agent a clear task, set its access, and review the proposed changes.</sub></td><td>8 chapters<br>35 lessons</td></tr>
  </tbody>
</table>

</details>

<p align="center"><img src="assets/profile/thank-you-separator.svg" width="440" height="36" alt=""></p>

## Thank you

for taking the time to look beyond the finished screens. If something here helps you ask a better question about what you’re building, that’s a good reason to have shared it.

If you try an example and find a step that doesn’t hold up, or you’re working through a similar decision, [write to me](mailto:contact@yaqyn.dev).

**Abdulrahman M. Yaqyn** · [yaqyn.dev](https://yaqyn.dev/)
