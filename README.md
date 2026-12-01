<div align="center">
  <a href="https://github.com/Amansingh0807">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./groot-dark.gif">
      <source media="(prefers-color-scheme: light)" srcset="./groot-light.gif">
      <img src="./groot-dialogue-light-typing.gif" alt="A Groot and Rocket conversation" width="938">
    </picture>
  </a>
</div>

<h1 align="center">Hi 👋, I'm Aman Singh</h1>
<h3 align="center">🚀 Software Engineer, building AI-powered products end to end, from LLM pipelines to production-grade backends</h3>

<p align="center">
  <a href="https://linkedin.com/in/amansingh08"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
  <a href="mailto:amansingh080704@gmail.com"><img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white"/></a>
  <a href="https://github.com/Amansingh0807"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/></a>
  <img src="https://komarev.com/ghpvc/?username=Amansingh0807&style=for-the-badge&color=36BCF7" alt="profile views"/>
</p>

---

### 🧑‍💻 About Me

- 🎓 Final-year **B.Tech** student at **Guru Gobind Singh Indraprastha University** CGPA **9.40/10** (Top 1% of my batch)
- 💼 Previously a **Launchpad Trainee at PwC Acceleration Center** Rank 19 nationally, Rank 1 in college
- 🧪 Previously **Software Trainee Member at Atlas Research** built backend workflows supporting 100K+ concurrent users
- 🔭 Building **CLIQ Code**, an AI CLI coding agent with a custom C++ execution engine
- 🌱 Deep in **Generative AI, LLM orchestration, and distributed systems** right now
- 💬 Ask me about **Full-Stack Development, Cloud, GenAI/LLM apps, System Design, DSA, and Open Source**
- ⚡ Fun fact: I once explained recursion... by explaining recursion

---

### 🛠️ Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=cpp,ts,js,java,react,nextjs,nodejs,html,css,aws,gcp,docker,kubernetes,postgres,mongodb,redis,postman,git,figma,vscode&perline=10" />
</p>

<table align="center">
<tr>
<td valign="top" width="50%">

**Languages**
`C++` `TypeScript` `JavaScript` `Java` `SQL`

**Frameworks & Runtimes**
`Node.js` `Next.js` `React` `REST/Webhooks` `OAuth`

**AI, GenAI & ML Ecosystem**
`Hugging Face` `RAG` `LangChain.js` `Google Colab`

</td>
<td valign="top" width="50%">

**Databases & Vector Stores**
`PostgreSQL` `MongoDB` `Redis` `Vector DB` `Supabase` `Convex` `Prisma`

**Cloud, DevOps & Tools**
`AWS` `Google Cloud` `Docker` `Kubernetes` `Terraform` `CI/CD` `Postman` `n8n` `Git`

</td>
</tr>
</table>

**System Design:** Distributed Systems · High Availability · Concurrency · Performance Optimization · Low-Level Design

---

### 🚧 Featured Projects

| Project | What it does | Stack |
|---|---|---|
| 🧠 [**CLIQ Code**](https://github.com/Fliq-Odd/cliq-code) | AI CLI coding agent : 17-module C++ engine, 4+ LLM providers, sandboxed execution with 5 permission tiers, 40% faster dev workflows | `C++` `Python` `LiteLLM` `pybind11` |
| 📝 [**GenForm**](https://github.com/Amansingh0807/GenForm) | AI-powered SaaS to generate & publish dynamic web forms from natural language : 500+ active users, zero marketing spend | `Next.js` `React` `Gemini API` `Prisma` `Stripe` `Supabase` |
| 🛰️ [**VeNeck**](https://github.com/Fliq-Odd/veneck) | Real-time crowd intelligence platform tracking 10,000+ attendees with sub-second latency, perimeter breach detection | `Node.js` `Socket.IO` `Next.js` `Supabase` `Turf.js` `Leaflet` |

---

### 🌍 Open Source

<table width="100%">
  <tr>
    <td width="28%" valign="top"><b><a href="https://github.com/kestra-io">Kestra</a></b><br/><sub>Workflow Orchestration</sub></td>
    <td width="72%">
      <b>Kestra Open-Source Contributor (350+ PRs)</b> — Core blueprints and cloud/database plugins:<br/><br/>
      <a href="https://github.com/kestra-io/blueprints/pulls?q=is%3Apr+state%3Aclosed+author%3AAmansingh0807"><img src="https://img.shields.io/badge/Blueprints-300%2B_PRs-8405FF?style=flat-square&logo=github&logoColor=white" /></a>
      <a href="https://github.com/kestra-io/plugin-gcp/pulls?q=is%3Apr+author%3AAmansingh0807"><img src="https://img.shields.io/badge/Plugin_GCP-10_Merged_%7C_1_Open-4285F4?style=flat-square&logo=googlecloud&logoColor=white" /></a>
      <a href="https://github.com/kestra-io/plugin-supabase/pulls?q=is%3Apr+state%3Aclosed+author%3AAmansingh0807"><img src="https://img.shields.io/badge/Plugin_Supabase-1_PR-3ECF8E?style=flat-square&logo=supabase&logoColor=white" /></a>
      <a href="https://github.com/kestra-io/plugin-googleworkspace/pulls?q=is%3Apr+state%3Aclosed+author%3AAmansingh0807"><img src="https://img.shields.io/badge/Google_Workspace-1_PR-EA4335?style=flat-square&logo=google&logoColor=white" /></a>
      <ul>
        <li><b>Cloud & AI Features:</b> Architected the end-to-end <b>GCP Billing</b> sub-module (<code>BillingExportQuery</code>, <code>BudgetAlertTrigger</code>, <code>GetBudget</code>, <code>ListBillingAccounts</code>), added <b>BigQuery Table Snapshots</b> (<code>CreateSnapshot</code>), and integrated <b>Vertex AI Embeddings</b> (<code>text-embedding-005</code>).</li>
        <li><b>Distributed Resilience:</b> Fixed <code>InterruptedException</code> state loss on completed BigQuery jobs, unlocked multi-hour query retries by removing the 15-min timeout cap, and hardened transient gRPC/HTTP2 dropout recovery.</li>
        <li><b>SDK & Data Correctness:</b> Fixed <b>Cloud Spanner</b> <code>ARRAY&lt;JSON&gt;</code>/<code>ARRAY&lt;BYTES&gt;</code> deserialization, <b>Vertex AI Gemini</b> safety-block crashes, <b>Firestore</b> immutable query chaining, <b>GCS</b> partition bracket URI decoding, and BigQuery Pebble double-rendering.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td valign="top"><b><a href="https://github.com/meshery">Meshery (CNCF)</a></b><br/><sub>Cloud Native Management</sub></td>
    <td>
      <b>Certified Meshery Contributor (35+ PRs)</b> — Server fixes, API validation & Kubernetes controller fixes:<br/><br/>
      <a href="https://github.com/meshery/meshery/pulls?q=is%3Apr+state%3Aclosed+author%3AAmansingh0807"><img src="https://img.shields.io/badge/Meshery_Core-25%2B_PRs-00B39F?style=flat-square&logo=cncf&logoColor=white" /></a>
      <a href="https://github.com/meshery/meshery-operator/pulls?q=is%3Apr+state%3Aclosed+author%3AAmansingh0807"><img src="https://img.shields.io/badge/Meshery_Operator-10%2B_PRs-326CE5?style=flat-square&logo=kubernetes&logoColor=white" /></a>
      <ul>
        <li><b>Meshery Core:</b> Contributed 25+ PRs focused on backend server fixes and core platform stability.</li>
        <li><b>Meshery Operator:</b> Contributed 10+ PRs resolving Kubernetes API validation issues and controller reconciliation fixes.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td valign="top"><b><a href="https://github.com/stdlib-js/stdlib">stdlib.js</a></b><br/><sub>Scientific Numerical Library</sub></td>
    <td>
      Core mathematical & numerical standard library contributions for JavaScript/Node.js:<br/><br/>
      <a href="https://github.com/stdlib-js/stdlib/pulls?q=is%3Apr+is%3Amerged+author%3AAmansingh0807"><img src="https://img.shields.io/badge/stdlib.js-55%2B_Merged_PRs-F7DF1E?style=flat-square&logo=javascript&logoColor=black" /></a>
    </td>
  </tr>
  <tr>
    <td valign="top"><b><a href="https://github.com/volcano-sh/kthena">Volcano (Kthena)</a></b><br/><sub>AI / LLM Inference & Batch</sub></td>
    <td>
      <b>Volcano (Kthena) Contributor</b> — <i>Worked across fixes on router</i>:<br/><br/>
      <a href="https://github.com/volcano-sh/kthena/pulls?q=is%3Apr+state%3Aclosed+author%3AAmansingh0807"><img src="https://img.shields.io/badge/Volcano_Kthena-2_PRs-FF6F00?style=flat-square&logo=cncf&logoColor=white" /></a>
    </td>
  </tr>
  <tr>
    <td valign="top"><b>Active PRs & Triage</b><br/><sub>AI Agents & Multi-Cluster</sub></td>
    <td>
      Ongoing open PRs and active issue triage across cloud-native & AI ecosystems:<br/><br/>
      <a href="https://github.com/google/adk-java/pulls?q=is%3Apr+is%3Aopen+author%3AAmansingh0807"><img src="https://img.shields.io/badge/Google_ADK--Java-2_Open_PRs-4285F4?style=flat-square&logo=google&logoColor=white" /></a>
      <a href="https://github.com/karmada-io/karmada/pulls?q=is%3Apr+is%3Aopen+author%3AAmansingh0807"><img src="https://img.shields.io/badge/Karmada-1_Open_PR-326CE5?style=flat-square&logo=cncf&logoColor=white" /></a>
    </td>
  </tr>
</table>

---

### 🏆 Achievements

- 🥇 Winner — Prod-e-G Hackathon (DSEU), out of 500+ teams
- 🥈 Runner-up — Hack-to-Skill & HackWave national hackathons
- 🏅 Finalist — Colosseum 2024, top teams out of 2 lakh+ students globally
- ☁️ **Google Cloud Associate Cloud Engineer** certified
- 📈 LeetCode Contest Rating: **1678**

---

### 🎖️ Certifications & Badges

<h3 align="center"> Cloud & Others</h3>

<div align="center">
  <table align="center">
    <tr>
      <td align="center" width="210">
        <a href="https://www.credly.com/badges/c31881ed-361d-4fac-a3cf-ad4fa067ff3e/public_url">
          <img src="https://images.credly.com/images/08096465-cbfc-4c3e-93e5-93c5aa61f23e/image.png" height="135" alt="Google Cloud Associate Cloud Engineer" />
        </a>
        <br />
        <b>Google Cloud ACE</b>
      </td>
      <td align="center" width="210">
        <a href="https://www.credly.com/badges/f2dddf46-92db-49ba-a153-bedf43091e72/public_url">
          <img src="https://images.credly.com/size/340x340/images/446d7964-730d-4361-a6e7-06c4b59f88e3/image.png" height="135" alt="Google Cloud Computing Foundations Certificate" />
        </a>
        <br />
        <b>Cloud Computing Foundations</b>
      </td>
      <td align="center" width="210">
        <a href="https://credentials.redis.io/94d5448d-dca6-4def-8df9-fa908aba11b8#acc.tAEBZM8V">
          <img src="./redis-se.png" height="135" alt="Redis Certified" />
        </a>
        <br />
        <b>Redis Certified</b>
      </td>
    </tr>
  </table>
</div>

<h3 align="center">Meshery (Layer5)</h3>

<div align="center">
  <table align="center">
    <tr>
      <td align="center" width="190">
        <a href="https://cloud.layer5.io/user/e915fe11-cd37-4701-9e66-2390ed7f3aae?tab=badges&badge=certified-meshery-contributor">
          <img src="https://badges.layer5.io/assets/badges/certified-meshery-contributor/certified-meshery-contributor.png" height="135" alt="Certified Meshery Contributor" />
        </a>
        <br />
        <b>Certified Contributor</b>
      </td>
      <td align="center" width="190">
        <a href="https://cloud.layer5.io/user/e915fe11-cd37-4701-9e66-2390ed7f3aae?tab=badges&badge=first-design">
          <img src="https://badges.layer5.io/assets/badges/first-design/first-design.png" height="135" alt="First Design" />
        </a>
        <br />
        <b>First Design</b>
      </td>
      <td align="center" width="190">
        <a href="https://cloud.layer5.io/user/e915fe11-cd37-4701-9e66-2390ed7f3aae?tab=badges&badge=first-collaborator">
          <img src="https://badges.layer5.io/assets/badges/first-collaborator/first-collaborator.png" height="135" alt="GitOps with Friends" />
        </a>
        <br />
        <b>GitOps with Friends</b>
      </td>
      <td align="center" width="190">
        <a href="https://cloud.layer5.io/user/e915fe11-cd37-4701-9e66-2390ed7f3aae?tab=badges&badge=first-share">
          <img src="https://badges.layer5.io/assets/badges/first-share/first-share.png" height="135" alt="Sharing is Caring" />
        </a>
        <br />
        <b>Sharing is Caring</b>
      </td>
    </tr>
  </table>
  <br />
  <sup><a href="https://badges.layer5.io">Explore Layer5 Badge Ecosystem</a></sup>
</div>

---



### 📊 GitHub Stats

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=Amansingh0807&show_icons=true&theme=radical&hide_border=true&count_private=true" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Amansingh0807&layout=compact&theme=radical&hide_border=true" />
</p>

<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=Amansingh0807&theme=radical&hide_border=true" />
</p>

<p align="center">
  <img src="https://github-profile-trophy.vercel.app/?username=Amansingh0807&theme=radical&no-frame=true&row=1&column=6" />
</p>

---

### ✍️ Quote of the Day

<p align="center">
  <img src="https://quotes-github-readme.vercel.app/api?type=horizontal&theme=radical" />
</p>

---

### 💰 Support My Work

<p align="center">
  <a href="https://buymeacoffee.com/amansingh08"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-ffdd00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black"/></a>
  <a href="https://patreon.com/Amansingh08"><img src="https://img.shields.io/badge/Patreon-F96854?style=for-the-badge&logo=patreon&logoColor=white"/></a>
  <a href="https://github.com/sponsors/Amansingh0807"><img src="https://img.shields.io/badge/GitHub%20Sponsors-181717?style=for-the-badge&logo=github&logoColor=white"/></a>
  <a href="https://opencollective.com/aman-singh4"><img src="https://img.shields.io/badge/Open%20Collective-7FADF2?style=for-the-badge&logo=opencollective&logoColor=white"/></a>
</p>

<h3 align="center">Thank you so much for visiting 🙏❤️</h3>
