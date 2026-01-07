# **SE100 & SE200 Redesign: The "AI-First" Pedagogy for Web Engineering**

**Updated January 2026**

[SE100 & SE200 Redesign: The "AI-First" Pedagogy for Web Engineering	1](#heading=)

[Executive Summary: Disrupting the Coding Bootcamp Model	2](#heading=)

[1\. Pedagogical Framework: The Shift to AI-Mediated Learning	3](#heading=)

[1.1 Critique of the Syntax-First Model in Today’s landscape	3](#heading=)

[1.2 The "Predict-Verify-Refine" Pedagogy	3](#heading=)

[1.3 The Glass Box Theory	4](#heading=)

[2\. Technology Stack Strategy	4](#heading=)

[2.1 The IDE	4](#heading=)

[2.2 The Prototyper	5](#heading=)

[2.3 The Cloud Provider	6](#heading=)

[2.4 The Framework: Next.js (App Router) & Supabase	6](#heading=)

[2.5 Value Add: Analytics and Logging (Optional)	6](#2.5-value-add:-analytics-and-logging-\(optional\))

[3\. Competitive Analysis: The "AI-First" Advantage	6](#heading=)

[3.1 Syllabus Feature Comparison	6](#heading=)

[3.2 ROI Analysis for the Student	8](#heading=)

[3.3 Addressing the "Cheating" Objection	8](#heading=)

[4\. Employability & Career Strategy in the AI Era	8](#4.-employability-&-career-strategy-in-the-ai-era)

[4.1 The "Applied AI" Resume Strategy	8](#4.1-the-"applied-ai"-resume-strategy)

[4.2 The "Product-First" Portfolio	9](#4.2-the-"product-first"-portfolio)

[5\. Technical & Implementation Risks	9](#5.-technical-&-implementation-risks)

[5.1 The "Hallucination" Risk	9](#5.1-the-"hallucination"-risk)

[5.2 Tooling Cost & Access	10](#5.2-tooling-cost-&-access)

[5.3 Teacher Competency	10](#5.3-teacher-competency)

[5.4 Indeterminate Demonstrations	10](#5.4-indeterminate-demonstrations)

[6\. Goal: The Future-Proof Developer	10](#6.-goal:-the-future-proof-developer)

[7\. Marketing Angle	11](#7.-marketing-angle)

[8\. Curriculum Design	11](#heading=)

[8.1 SE100 Design	11](#8.1-se100-design)

[Course Outline	11](#heading=h.sluei35ga3ku)

[8.2 SE200 Design	15](#8.2-se200-design)

[Works referenced (thanks AI for summarising)	17](#heading=)

## 

---

## **Executive Summary: Disrupting the Coding Bootcamp Model**

The paradigm of software engineering education is currently undergoing one of its most significant transformations since the advent of high-level programming languages and the shift towards Cloud infrastructures.

The traditional pedagogical model (that current SE100 follows) relies on a bottom-up approach: teaching syntax, then logic, then application structure, and finally deployment. This "tell-and-practice" method places a high cognitive load on absolute beginners, requiring them to master abstract syntax rules before experiencing the gratification of a functional product. 

However, the emergence of generative artificial intelligence (GenAI) services and AI-native integrated development environments (IDEs) such as Cursor, Claude Code and Bolt.new / v0.dev has rendered this syntax-first approach obsolete. The core competency of a modern software engineer is shifting from "code generation" to "system architecture," "verification," and "debugging."

This document serves as a prelude and high-level curriculum design for a 2-phased 6-lesson (18-hour) course titled **SE100** and **SE200** **"AI-Assisted Full-Stack Engineering"**. This curriculum is engineered to outperform the existing *SE100: Responsive Web Development* offering. 

While the old curriculum focuses on manual HTML/CSS construction and basic JavaScript iteration, the proposed curriculum leverages an "AI-First" methodology. We will acknowledge AI as a productivity booster for experienced developers, and a crucial scaffolding mechanism for beginners to “jump steps” and speed through syntaxes to have more fast-to-value engagement with architectures within 30 hours of study.

Our analysis draws upon industry experience in Grab, on Social Media Tech influencers, and research papers. There is also extensive experimentation with the few tools listed as well as industry favourites. 

My report argues that by inverting the learning pyramid—starting with deployment and complex functionality via AI, then drilling down into syntax for verification—we can produce learners who are not just "coders," but "product builders" capable of deploying sophisticated full-stack applications that far exceed the static websites produced by traditional bootcamps.

## ---

## **1\. Pedagogical Framework: The Shift to AI-Mediated Learning**

To understand why the proposed curriculum is of more relevance today, we first analyze the limitations of the existing model and the theoretical basis for the "AI-First" shift. 

The traditional "tell-and-practice" methodology, used by SE100 and standard university courses, follows a linear trajectory: explaining a concept (e.g., a for loop), showing syntax, and having students write code to reproduce it.1

### **1.1 Critique of the Syntax-First Model in Today’s landscape**

The existing SE100 syllabus dedicates early lessons to "Internet Architecture, HTML and CSS" and "JavaScript Data Types and Decision Structures".2 While foundational, this approach suffers from delayed gratification and high friction. Novices frequently encounter syntax errors and set-up issues that prevent code execution. These "low-level" barriers often lead to frustration and disengagement before the student has grasped the "high-level" logic of what they are trying to build.3

Research indicates that focusing heavily on code writing at the expense of code reading forces novices to grapple with syntax and logic simultaneously, overwhelming their cognitive load capabilities.4 In this model, the student is manually laying bricks without understanding the blueprint (architecture). They tend to lose sight of the long term goal. 

### **1.2 The "Predict-Verify-Refine" Pedagogy**

The proposed curriculum adopts a **"Predict-Verify-Refine", 3-stepped** pedagogical framework, which aligns with modern research on AI in education. 

In this model, the AI acts as the primary "generator" of code, while the student assumes the role of "reviewer" and "architect.". You may think of this as the “Senior Engineer” mindset.

| Pedagogical Stage | Student Action | AI Role | Cognitive Focus |
| :---- | :---- | :---- | :---- |
| **1\. Generate** | Formulate high-level intent (Prompt Engineering). | Generate implementation code (Syntax & Boilerplate). | System Design & Requirement Specification. |
| **2\. Predict** | Read the generated code *before* execution. | (Passive) | Code Comprehension & Logic Tracing.5 |
| **3\. Verify** | Execute code and observe outcome vs. intent. | Run-time execution. | Testing & Validation. |
| **4\. Refine** | Modify code to fix bugs or alter behavior. | Assist in debugging/refactoring. | Syntax & Detailed Implementation. |

Instead of assessing whether a student can write a map function from memory, we assess whether they can *prompt* an AI to generate a map function, *verify* that it correctly transforms the data, and *debug* it if the AI hallucinates.6 

### **1.3 The Glass Box Theory**

A critical risk of AI-assisted curriculum is the "Black Box" problem, where learners produce code (slop) they do not understand. To mitigate this, our curriculum employs "Glass Box" scaffolding. While we use AI to generate (relatively) complex features, the lessons explicitly pause to "open the box." Students are required to "read" the AI-generated code and explain specific lines (e.g., "Why did the AI use useEffect here?"). This leverages the finding that "code reading" and "tracing" are strong predictors of programming ability, arguably more so than writing syntax from scratch.4

![][image1]

All this would imply that the direction of “in-class practices” and “take-home assignments” will come with segments explaining thought process, evidence building (through chat history), and code tracing. This is in-line with SSG’s requirement of an OA at the end of the programme. 

## ---

## **2\. Technology Stack Strategy**

The choice of tools is not merely technical; it is strategic. To beat any other “Vibe Coding” bootcamps, we must establish ourselves as future-proof, and one way to do that is to position Heicoders as “tools-agnostic”, and guided by mental models. 

### **2.1 The IDE**

As Cost, again remains one of the biggest concerns, here is what we have found:

- Cursor costs $20 per seat per month. There is potential to work with Cursor as a Bootcamp provider. This would allow our learners to get free pro-seats for 1 year.   
- **(Preferred)** A close alternative, Google Anti-Gravity, has a generous weekly limit even on the free-tier.   
- Claude Code would cost $17 per seat per month. This sort of CLI IDE (like Codex) may not be ideal as a beginner tool.   
- An alternative is to use the z.ai GLM model and pair it with other IDEs, with costs of just $7.60 per account. [z.ai](http://z.ai) has lenient sharing limits (up to 4 concurrent connections) and can support generating multiple API keys. With [z.ai](http://z.ai) keys, we are able to utilise:    
  - Claude Code as a CLI IDE  
  - Zed as a GUI IDE (paired with github desktop for quick change reviews)

The curriculum will prefer the use of a GUI IDE. Compared to CLI IDEs, they are much more beginner friendly and allow learners to visually observe code changes. 

* **Deep Context:** The different IDEs indexes the entire codebase, allowing the AI to understand project-wide dependencies, which is critical for beginners who struggle to hold the entire system architecture in their head.8 The ability to “ask and explain” is also crucial for a first-timer.  
* **Student Accessibility:**   
  * Cursor offers a generous student plan (free Pro tier for one year), ensuring that this advanced tooling does not impose financial barriers, neutralizing a potential cost objection.10  
  * [z.ai](http://z.ai)’s GLM Model provides the easiest way to share AI usage across multiple users and is the most price competitive. Its compatibility with multiple IDEs is also impressive.

Hereon, we will mention this suite of tools as IDE.

### **2.2 The Prototyper**

As Cost remains one of the biggest concerns, there are a few main service providers with the same value propositions.

- Bolt.new  
- Lovable  
- Vercel V0.dev  
- Replit  
- Google AI Studio

The browser-based "text-to-web-apps" tool allows students to generate, run, and deploy an (arguably) full-stack application from a single prompt.13 The generated codebase will act as the foundation scaffold for subsequent lessons. 

This provides a "Wow" factor—building a deployed app in the first hour. It serves as the "hook" before moving to the deeper engineering work on the IDE. 

Hereon, we will mention this suite of tools as “prototyper”

### **2.3 The Cloud Provider**

We have decided on using Vercel due to its edge over other platforms for ease of deployment, community support, generous free-tiers, and simply its compatibility with our chosen framework (NextJS). 

For Database, we have chosen Supabase as the cloud database provider for the same reasons. 

### **2.4 The Framework: Next.js (App Router) & Supabase**

While existing SE100 focuses on "Responsive Web Development" (implying potentially static or simple single-page apps), our curriculum targets **" Engineering".** Instead of incorporating the curriculum to include an additional server with another language or framework, we will simply leverage on NextJS and introduce server-side concepts on the NextJS server. 

* **Next.js 15+:** The industry standard for SSR development. Its file-system-based routing simplifies the mental model for beginners (a file in a folder *is* a route) compared to older React Router setups.15  
* **Supabase:** A "Backend-as-a-Service" that provides a real PostgreSQL database, Authentication, and Edge Functions. Crucially, Supabase has an AI assistant that can generate SQL schemas from natural language ("Create a table for users with a foreign key to posts"), allowing students to perform database engineering without mastering complex SQL syntax immediately.17

### **2.5 Value Add: Analytics and Logging (Optional)** {#2.5-value-add:-analytics-and-logging-(optional)}

While we only wish to focus on the development part, we should also touch on some important components of an engineered product. This is to be explored strictly as an auxiliary, and may not be included in the curriculum if time does not permit. These additional value-adds assume that learners are able to grasp the difference between environments (Development vs Staging vs Production)

- **Analytics**: Google Analytics / PostHog  
- **Logging**: Deploy on Vercel \+ Vercel Logs, OR Deploy on Railway \+ Railway Logs

---

## **3\. Integrity Risks with AI tools**

### **3.1 Addressing the "Cheating" Objection**

A common criticism of AI in education is that it facilitates cheating or superficial learning. Our existing curriculum might flaunt the manual approach ensuring "real" understanding over using AI tools.   
**Counter-Strategy:** Our curriculum incorporates "Glass Box" verification. In each classwork and assignment, students cannot progress by simply pasting code. They must be able to explain. We assess "Code Reading" and "Debugging" capabilities, which effectively proves understanding. If a student can debug a hallucinated AI response, they understand the code better than someone who memorized the syntax but can't apply it.

---

## **4\. Employability & Career Strategy in the AI Era** {#4.-employability-&-career-strategy-in-the-ai-era}

The elephant in the room: **Will companies hire "AI-assisted" beginners?** 

Recent data from 2024 and 2025 indicates a seismic shift in the entry-level job market. A Stanford Digital Economy study reveals a **13-20% decline** in employment for early-career engineers in AI-exposed roles. This suggests that the "junior developer" role as defined by traditional bootcamps (e.g., someone who converts tickets into basic code) is disappearing.

However, demand for "AI Engineers", “Product Engineers”, and developers capable of system architecture is **surging**. This curriculum is specifically designed to bridge the "missing middle"—graduating students who may be juniors in years of experience but are "AI-augmented mid-levels" in capability.

### **4.1 The "Applied AI" Resume Strategy** {#4.1-the-"applied-ai"-resume-strategy}

Graduates of Heicoders will likely list skills like "HTML," "CSS," and "Basic React". In a market saturated with juniors, this is no longer sufficient. Our graduates will list a fundamentally different skill set that aligns with 2025 employer demands:

* **Prompt Engineering & Orchestration:** "Designed complex multi-step prompts to generate Type-Safe React components."  
* **AI-Assisted Debugging**  
* **System Architecture** "Deployed a full-stack SaaS with Server Actions."  
* **Rapid Prototyping** 

### **4.2 The "Product-First" Portfolio** {#4.2-the-"product-first"-portfolio}

Employers are increasingly looking for "Product Engineers"—developers who care about the user outcome, not just the code syntax. (as i love to describe my relationship with programming, coding is to me a means to an end-- shipping product; not an end in itself-- becoming a bulletproof programmer)

* **Existing Portfolio / Competitor Portfolio:** A static weather app or a simple to-do list. This signals "I can follow a tutorial."  
* **Our Portfolio (WealthWise):** A live SaaS with **Authentication**, **Database**, and **AI Intelligence**. This signals "I can commit to an idea to build and ship a product."  
* **Differentiation:** During interviews, our students can show the *git history* of how they collaborated with AI. They can explain *why* they rejected an AI suggestion or how they fixed an AI hallucination. This demonstrates **critical thinking** and **verification skills**, which are the new top-tier traits for hiring.

---

## **5\. Technical & Implementation Risks** {#5.-technical-&-implementation-risks}

### **5.1 The "Hallucination" Risk** {#5.1-the-"hallucination"-risk}

AI models (even Gemini 3 and Claude Opus 4.5 on the date of writing this) can generate deprecated code or security vulnerabilities (e.g., putting API keys in client-side code).

* **Mitigation:** Environment Variables and .env files. The curriculum treats the AI as a "Junior Developer" whose work must be audited for security, turning the risk into a teaching moment.   

### **5.2 Tooling Cost & Access** {#5.2-tooling-cost-&-access}

While the IDEs and prototypers are powerful, they have cost implications.

* **Mitigation:** The curriculum will balance cost with utility. We must ensure the skills of mastering the tools are transferable enough for this day and age. At the same time we have to keep costs pragmatic as well. 

### **5.3 Teacher Competency** {#5.3-teacher-competency}

This curriculum requires instructors who are not just coders, but expert *prompt engineers* and *system architects*. They must be comfortable live-debugging AI output, which is unpredictable. This may serve to be difficult as new and old Engineers both often lack either one side of the experience. 

* **Requirement:** Onboarded Instructors must shadow course runs effectively. New Instructors must be evaluated to be proficient with traditional and new-school programming techniques.

### **5.4 Indeterminate Demonstrations** {#5.4-indeterminate-demonstrations}

Live‑debugging AI output is chaotic if we don’t standardize prompts, scaffolds, and failure playbooks. However, some variations in output still should be expected-- as with the nature of generative-AI.  

* **Requirement:** To counter this, we will provide Instructors with a set of well-crafted prompts for each lesson. 

---

## **6\. Goal: The Future-Proof Developer** {#6.-goal:-the-future-proof-developer}

By moving from a "Syntax-First" to an "Architecture-First" model, we align education with the reality of the modern workplace, where AI assistance is ubiquitous. 

1. **Accelerating Output:** Students build in Lesson 1 what we used to build in Lesson 5\.  
2. **Deepening Complexity:** AI scaffolding allows coverage of a truly Full-Stack application—topics usually reserved for intermediate courses.  
3. **Modernizing Tooling:** Teaching Cursor and Bolt.new ensures students are proficient with the tools of the future, not just the tools of the past.

By implementing a 2-phased 6-lessons trajectory, the course delivers a high-impact, portfolio-ready FinTech application that demonstrates mastery not just of code, but of *creation*.

## ---

## **7\. Marketing Angle** {#7.-marketing-angle}

Proceed to talk about product engineering \> becoming a “developer”.  
Compare with other competitors \+ previous edition of SE100: faster to speed, more updated contents.

## ---

## **8\. Curriculum Design**

With lessons gathered from previous runs of SE100 and SE200, the decision forward is to preserve the split between the 2 courses. However, we would condense the 2 courses into a 6-lesson course instead of the 10-lesson course currently. 

### **8.1 SE100 Design** {#8.1-se100-design}

| 1 | Lesson 1 Topics |  |
| :---: | :---- | :---- |
|  | **\[Admin\]** Pre Course Brief **\[Concept\]** Introduction of Internet and the Modern Internet **\[Admin\]** Activity to understand motivations \+ technical background \+ goal **\[Concept\]** Introduction of the Modern Web App (Full Stack) **\[Practice\]** Basic Prompting (RTCO: Role, Task, Context, Output) **Break** **\[Practice\]** How to read **HTML** and Introduction of Common HTML usages **\[Practice\]** How to read **CSS** and Introduction of Common CSS usages **\[Demo\]** Generating a one-shot landing page with Prototyper **\[Admin\]** Runthrough explanation for assignment 1 |  |
|  | **Learning 1 Outcomes** | **Assignment 1** |
|  | Explain the client-server model and the HTTP request-response cycle Read and predict the output of HTML & CSS code without execution (Glass Box) Write effective prompts for UI generation using RTCO framework (Role-Task-Context-Output) Deploy a live, multi-section landing page using a web app generator (Bolt.new/Lovable) | **(45 \- 60 minutes)**  Replicate one modern landing page (no logic) using online prototyper. (10 minutes) Code and Screenshots in Zip (5 minutes) Chat History Screenshots (30 \- 45 minutes) Explanation of each file in English. (Word Doc) |
| **2** | **Lesson 2 Topics** |  |
|  | **Pre-requisite:** Github account set up Git installed on local machines **\[Recap\]** Double down on HTML CSS  **\[Concept\]** Git single-dev workflow: init, add/commit, log, revert basics, “commit discipline.” **\[Practice\]** AI IDE introduction (Cursor/Zed/others) and how it differs from “chat in browser.” **\[Practice\]** IDE modes: autocomplete vs chat vs agent; what each is good/bad for. **\[Practice\]** Spec Modern workflow: prompt → refine → new thread; controlled iterations for UI changes : add/remove elements \+ re-style elements Break **\[Concept\]** JavaScript data types, functions, iteration (as reading/comprehension first). **\[Practice\]** Logic Injection: Adding a "Dark Mode" toggle or "Click Counter" to the L1 page  **\[Practice\]** Using AI to generate a small JS program \+ explain it (predict/verify/refine) **\[Admin\]** Runthrough explanation for assignment 2 |  |
|  | **Learning 2 Outcomes** | **Assignment 2** |
|  | Initialize a Git repository and commit changes with version control discipline Navigate IDE and explain the difference between autocomplete, chat, and agent modes Write a technical engineering specification using an LLM Build a simple JavaScript program with LLM assistance and explain the code  | **(15 \- 30 minutes)**  Use LLM to craft an “Eng Spec” based on our pre-picked web pages.  Engineering Spec, with at least 3 to 5 refinement prompts Chat History Screenshots Written Question & Answer **(15 \- 30 minutes)**  Task 1: Write a JS Script with the help of AI  Code (2 files)  Explain the code with help of AI Generate/Draw diagrams to elaborate logic Written Question & Answer |
| **3** | **Lesson 3 Topics** |  |
|  | **Pre-requisite:** NodeJS installed **\[Recap\]** JS fundamentals: reinforce functions/iterations through code reading \+ tracing **\[Concept\]** React \+ Next.js structure: how HTML/CSS/JS map into components \+ pages/routes **\[Practice\]** Scaffold an empty Next.js app, then port prior HTML/CSS/JS into Next.js with AI assistance Break **\[Concept\]** How to read **React** and Introduction of Common React Structure **\[Concept\]** How to read **Common React Hooks** **\[Admin\]** Runthrough explanation for assignment 3 |  |
|  | **Learning 3 Outcomes** | **Assignment 3** |
|  | Create table using Supabase Implement user authentication (sign up, log in, protected routes Deploy a full-stack app to Vercel with a live database | Should double down on HTML/CSS/JS |
| **4** | **Lesson 4 Topics** |  |
|  | **\[Recap\]** HTML/CSS/JS inside React/Next.js Client Components (reinforce fundamentals inside framework) **\[Concept\]** Servers: what the Next.js server is and why it exists (beyond “just React”) **\[Concept\]** SSR vs CSR: decision matrix for when/why (not just definitions) Break  **\[Practice\]** Debugging end-to-end with AI: reproduce → isolate → fix → verify loop **\[Concept\]** APIs: how API calls connect UI to external data; JSON \+ REST basics **\[Practice\]** Use AI to write client-side API calls and validate correctness via runtime \+ Network tab **\[Admin\]** Capstone guidance kickoff (unguided spec submission) |  |
|  | **Learning 4 Outcomes** | **Assignment 4** |
|  |  | **(45 \- 60 minutes)** TBC Capstone Guidance (Ungraded) Submit prompt to craft a engineer spec for review |
| **5** | **Lesson 5 Topics** |  |
|  | **\[Concept\]** Databases: why they exist, what problems they solve (relate to Excel on Steroids) **\[Concept\]** DB solution landscape \+ how to choose (fits your “tool-agnostic” positioning) **\[Practice\]** Provisioning Supabase & connecting Environment Variables **\[Practice\]** Migrations: what migration files represent and how to read them with AI Break **\[Practice\]** Inject CRUD flows from app ↔ database (end-to-end) **\[Practice\]** Deployment with Vercel (incl. environment variables posture) **\[Admin\]** Capstone spec iteration \+ readiness check |  |
|  | **Learning 5 Outcomes** | **Assignment 5** |
|  |  | **(45 \- 60 minutes)** Configure a new table and connect it to the app Create a new table with LLM assisted SQL Commands Edit table (Add column, Add Data, Delete Data) Capstone Guidance (Ungraded) Submit engineering spec for review |
| **6** | **Lesson 6 Topics** |  |
|  | End-to-end “live build” walkthrough: spec → design → code → deploy, emphasizing the AI-assisted workflow Verification habits: code reading, sanity checks, and debugging playbooks during live changes |  |
|  | **Learning 6 Outcomes** | **Capstone Project** |
|  |  |  |

### 

### **8.2 SE200 Design** {#8.2-se200-design}

If SE100 builds a car that moves, SE200 ensures it doesn't explode when it speeds up.

| 1 (7) | Lesson 1 Topics |  |
| :---: | :---- | :---- |
|  | **\[Admin\]** Pre Course Brief **\[Concept\]** Git (Collaborative Branching)  **\[Practice\]** Building a full fledge form with Server Side, and Client-side validation connected to the database with form libraries **\[Concept\]** Basic Relational Data: Foreign Keys (1:Many) and Joins Break **\[Concept\]** Uploading Images into DB via storage bucket solutions **\[Concept\]** Advancing towards Agentic (SE200) from Assistant (SE100): Using MCPs and Tools with AI IDEs \+ Reinforce Spec-driven from SE100 |  |
|  | **Learning 1 Outcomes** | **Assignment 1** |
|  |  |  |
| **2 (8)** | **Lesson 2 Topics** |  |
|  | **\[Recap\]** Building a Form \[Practice\] Implement a “Search” feature end-to-end **\[Concept\]** Beyond just APIs: polling vs. WebSockets vs. long-polling \[Concept\] Identifying Cases and Edge Cases \[Practice\] Realtime transaction with supabase realtime \+ Handling Connection Errors \[Practice\] Multi-stage UX: e.g. populate dropdown values |  |
|  | **Learning 2 Outcomes** | **Assignment 2** |
|  |  |  |
| **3 (9)** | **Lesson 3 Topics** |  |
|  | \[Practice\] Connecting to OpenAI LLM API (Building a basic LLM Chat Wrapper) \+ Prompt Design for Production MCPs, Token Limits & Cost Management,  |  |
|  | **Learning 3 Outcomes** | **Assignment 3** |
|  |  |  |
| **4 (10)** | **Lesson 4 Topics** |  |
|  | **\[Recap\]** Search feature and UX **\[Concept\]** Security Threats & Defenses Environment Variables & Secrets Error Logging & Monitoring Setting Up Logging (Vercel Logs / PostHog)  Background Jobs & Cron |  |
|  | **Learning 4 Outcomes** | **Assignment 4** |
|  |  |  |
| **5 (11)** | **Lesson 5 Topics** |  |
|  | **\[Concept\]** Expanding beyond basics Performance Metrics Optimization Hands-On Rate Limiting & DDoS Prevention Feature Flags & A/B Testing Scaling Considerations |  |
|  | **Learning 5 Outcomes** | **Assignment 5** |
|  |  |  |
| **6 (12)** | **Lesson 6 Topics** |  |
|  | End to end building of a full-fledge application |  |
|  | **Learning 6 Outcomes** | **Capstone Project** |
|  |  |  |

#### 

#### 

#### **Works referenced (thanks AI for summarising)**

1. Prediction versus production for teaching computer programming, accessed on December 3, 2025, [https://uclatall.com/pdfs/predictionversusproduction.pdf](https://uclatall.com/pdfs/predictionversusproduction.pdf)  
2. \[Mar Run 1\] SE100: Responsive Web Development | SGInnovate, accessed on December 3, 2025, [https://www.sginnovate.com/event/mar-run-1-se100-responsive-web-development](https://www.sginnovate.com/event/mar-run-1-se100-responsive-web-development)  
3. The Imparts and Pedagogical Challenges of AI- Generated Codes on Computer Programming Education at Introductory Level: Curriculum Design Recommendations \- ResearchGate, accessed on December 3, 2025, [https://www.researchgate.net/publication/394461192\_The\_Imparts\_and\_Pedagogical\_Challenges\_of\_AI-\_Generated\_Codes\_on\_Computer\_Programming\_Education\_at\_Introductory\_Level\_Curriculum\_Design\_Recommendations](https://www.researchgate.net/publication/394461192_The_Imparts_and_Pedagogical_Challenges_of_AI-_Generated_Codes_on_Computer_Programming_Education_at_Introductory_Level_Curriculum_Design_Recommendations)  
4. (PDF) Exploring The Effectiveness of Reading vs. Tutoring For Enhancing Code Comprehension For Novices \- ResearchGate, accessed on December 3, 2025, [https://www.researchgate.net/publication/380765688\_Exploring\_The\_Effectiveness\_of\_Reading\_vs\_Tutoring\_For\_Enhancing\_Code\_Comprehension\_For\_Novices](https://www.researchgate.net/publication/380765688_Exploring_The_Effectiveness_of_Reading_vs_Tutoring_For_Enhancing_Code_Comprehension_For_Novices)  
5. AI in the Classroom: From Code Writers to Code Readers \- How GenAI is Reshaping Computer Science Education \- zyBooks, accessed on December 3, 2025, [https://www.zybooks.com/ai-in-the-classroom-from-code-writers-to-code-readers/](https://www.zybooks.com/ai-in-the-classroom-from-code-writers-to-code-readers/)  
6. AI coding tools still suck at context — here's how to work around it \- LogRocket Blog, accessed on December 3, 2025, [https://blog.logrocket.com/fixing-ai-context-problem/](https://blog.logrocket.com/fixing-ai-context-problem/)  
7. The 8 Best AI Coding Tools in 2025, accessed on December 3, 2025, [https://medium.com/@datajournal/best-ai-coding-tools-cb323c5b9780](https://medium.com/@datajournal/best-ai-coding-tools-cb323c5b9780)  
8. Cursor vs. Copilot: Which AI coding tool is best? \[2025\] \- Zapier, accessed on December 3, 2025, [https://zapier.com/blog/cursor-vs-copilot/](https://zapier.com/blog/cursor-vs-copilot/)  
9. Cursor Docs, accessed on December 3, 2025, [https://cursor.com/docs](https://cursor.com/docs)  
10. Free Cursor Student Plan: Get 1 Year of AI Pro Features (2025) | Sealos Blog, accessed on December 3, 2025, [https://sealos.io/blog/cursor-free-for-students](https://sealos.io/blog/cursor-free-for-students)  
11. How I use Cursor (+ my best tips) \- Builder.io, accessed on December 3, 2025, [https://www.builder.io/blog/cursor-tips](https://www.builder.io/blog/cursor-tips)  
12. Students · Cursor, accessed on December 3, 2025, [https://cursor.com/students](https://cursor.com/students)  
13. Plans & pricing: Bolt's AI powered website and app builder, accessed on December 3, 2025, [https://bolt.new/pricing](https://bolt.new/pricing)  
14. Bolt.new vs Lovable: Which AI app builder dominates 2025? \- ToolJet Blog, accessed on December 3, 2025, [https://blog.tooljet.com/bolt-vs-lovable/](https://blog.tooljet.com/bolt-vs-lovable/)  
15. Learn Next.js | Next.js by Vercel \- The React Framework, accessed on December 3, 2025, [https://nextjs.org/learn](https://nextjs.org/learn)  
16. Building an AI-powered finance planner with full-stack Next.js and Nebius AI Studio, accessed on December 3, 2025, [https://nebius.com/blog/posts/building-ai-powered-finance-planner](https://nebius.com/blog/posts/building-ai-powered-finance-planner)  
17. Supabase for Beginners, accessed on December 3, 2025, [https://supabase.com/solutions/beginners](https://supabase.com/solutions/beginners)  
18. AI & Vectors | Supabase Docs, accessed on December 3, 2025, [https://supabase.com/docs/guides/ai](https://supabase.com/docs/guides/ai)  
19. Syllabus for Online AI Prompting Program \- UNC Charlotte, accessed on December 3, 2025, [https://ziplines.charlotte.edu/ai-prompting/syllabus](https://ziplines.charlotte.edu/ai-prompting/syllabus)  
20. The "Build an App in 1 Click" Myth: Why AI-Assisted Development Still Requires Real Product Thinking : r/SaaS \- Reddit, accessed on December 3, 2025, [https://www.reddit.com/r/SaaS/comments/1nmqsww/the\_build\_an\_app\_in\_1\_click\_myth\_why\_aiassisted/](https://www.reddit.com/r/SaaS/comments/1nmqsww/the_build_an_app_in_1_click_myth_why_aiassisted/)  
21. Mastering Cursor: How an AI Editor Changed the Way I Code in Rust | by Kamol \- Medium, accessed on December 3, 2025, [https://medium.com/by-devops-for-devops/mastering-cursor-how-an-ai-editor-changed-the-way-i-code-in-rust-fdc195e8f603](https://medium.com/by-devops-for-devops/mastering-cursor-how-an-ai-editor-changed-the-way-i-code-in-rust-fdc195e8f603)  
22. Get started with GitHub Copilot in VS Code, accessed on December 3, 2025, [https://code.visualstudio.com/docs/copilot/getting-started](https://code.visualstudio.com/docs/copilot/getting-started)  
23. Beginner Web Design Courses In Singapore (Skillsfuture), accessed on December 3, 2025, [https://heicodersacademy.com/se100-responsive-web-development-course/](https://heicodersacademy.com/se100-responsive-web-development-course/)  
24. Debug AI Code: 10 Tips to Solve Common Errors \- Phaedra Solutions, accessed on December 3, 2025, [https://www.phaedrasolutions.com/blog/debug-ai-code](https://www.phaedrasolutions.com/blog/debug-ai-code)  
25. FAQs | v0 Docs, accessed on December 3, 2025, [https://v0.app/docs/faqs](https://v0.app/docs/faqs)

[image1]: <data:image/png;base64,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>