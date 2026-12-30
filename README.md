# Microsoft 365 Copilot and Agent Administration Fundamentals (AB-900) Study Guide and Practice Questions (2026)

Practical open study guide for **Microsoft 365 Copilot and Agent Administration Fundamentals (AB-900)**: official exam format, domain weight breakdown, high-yield concepts, and 5 explained practice questions.

> Full interactive study guide and free 20-question timed mock: [PassIT AB-900 Study Guide](https://passitstudy.com/en/guides/msft_ab_900/) ([Español](https://passitstudy.com/guides/msft_ab_900/) | [Português](https://passitstudy.com/pt-br/guides/msft_ab_900/))

## Exam format at a glance

- **Exam code:** `AB-900`
- **Vendor:** Microsoft
- **Mock format:** 45 questions in 45 minutes
- **Passing threshold:** 70%
- **Official syllabus:** [Microsoft official exam guide](https://learn.microsoft.com/en-us/credentials/certifications/exams/ab-900/)

## Official syllabus domains and weights

Focus your first study sessions on **Data Protection and Governance for Microsoft 365 and Copilot** (38% of the exam).

| Domain | Weight |
| :--- | :---: |
| Data Protection and Governance for Microsoft 365 and Copilot | 38% |
| Core Features and Objects of Microsoft 365 Services | 33% |
| Basic Administrative Tasks for Copilot and Agents | 29% |

## High-yield concepts and exam traps

### Definition and architecture of Copilot

Microsoft 365 Copilot is like an assistant that already knows everything you see in your email and documents, and helps you write or analyze without needing to search the internet.

Microsoft 365 Copilot is a generative AI assistant integrated into Microsoft 365 applications that uses large language models (LLM) to understand and generate content, and is designed to access user data through Microsoft Graph.

- Copilot is not a generic chatbot, but a contextual AI that operates within Word, Excel, PowerPoint, Teams, Outlook and other apps
- Uses OpenAI LLM tuned for corporate data and regulatory compliance
- Connects to Microsoft Graph to access emails, documents, calendars and structured data
- Does not persistently store user data between sessions

### Microsoft 365 Admin Center (M365AC)

The Microsoft 365 Admin Center is like the control panel of your technology company, where the administrator can turn on or off services like Copilot for each person.

Microsoft 365 Admin Center is the starting point to enable or disable Copilot for specific users or groups, manage licenses, and configure M365 services.

- Access to the licenses section to assign Microsoft 365 Copilot
- User and group management to control who has access to Copilot
- Overview of service status and Microsoft notifications
- Starting point for identity and security administration tasks

### Exam details and strategy

The exam is like a 60-minute race: run at a steady pace and save energy for the end.

The AB-900 exam lasts 60 minutes with approximately 40-50 multiple-choice questions. The format includes single-answer questions and multiple-answer questions. It is recommended to spend 1 minute per question, leaving 10 minutes for review.

> **Tip:** Mark the questions you don't know and return to them. Use the remaining time to review.

### Types of agents and Copilot Studio

A pre-configured agent is like a generic chatbot, while a custom agent is like hiring an expert you train yourself with your own data and specific rules.

Agents are independent AI entities that can be created and managed through Copilot Studio, offering more customizable capabilities than the Copilot built into the apps.

- Pre-configured agents: ready-to-use solutions with minimal configuration (e.g., basic technical support)
- Custom agents: created with specific instructions, own knowledge and actions defined by the administrator
- Copilot Studio: low-code environment to design, test and publish agents
- Agents can operate outside M365 apps (web, Teams, Power Platform)

### Copilot Configuration in M365 Admin Center

Configuring Copilot is like enabling an app on your phone: first you verify the user has the "right plan" (license), then you grant permission to use it from the main admin panel, and finally you can see who is using it.

Microsoft 365 Copilot configuration is done from the Microsoft 365 Admin Center (M365AC) by navigating to the Services and applications section, selecting Copilot, and assigning licenses to users or groups via assignment policies.

- Navigate to Microsoft 365 Admin Center > Services and applications > Microsoft 365 Copilot
- Verify that users have base M365 E3/E5 or F1/F3 license assigned
- Enable Copilot for individual users or via security groups
- Configure usage policies and restrictions by department or role
- Verify deployment status in the Copilot telemetry dashboard

## Sample practice questions (with explanations)

### Question 1

Which statement accurately describes authorization in Microsoft 365?

- **A.** A process that requires additional authentication methods for an identity to access resources
- **B.** A process to verify whether an identity has permission to access a resource
- **C.** A process to verify whether an identity is really who or what it claims to be
- **D.** A process to validate an identity from an external system

<details>
<summary>Show answer and explanation</summary>

**Correct answer: B**

In Microsoft 365, authentication verifies that an identity is who it claims to be, while authorization checks whether that identity has permission to access a specific resource; therefore, option B is correct. Option C describes authentication, not authorization. Option A describes multifactor authentication or Conditional Access with additional requirements, which are enhanced authentication mechanisms. Option D describes federation or validation of external identities, which also belongs to authentication and trust between directories.

</details>

### Question 2

You need to allow users to use an external system as a knowledge source for custom Microsoft 365 Copilot agents. What should you configure in the Microsoft 365 admin center?

- **A.** Settings
- **B.** Overview
- **C.** Agents
- **D.** Connectors
- **E.** Billing & usage
- **F.** Search

<details>
<summary>Show answer and explanation</summary>

**Correct answer: D**

For custom Microsoft 365 Copilot agents to use an external system as a knowledge source, you must configure a Microsoft 365 connector from the Connectors section (D) of the admin center, which allows external content to be indexed and exposed to Copilot and declarative agents. Settings (A) contains tenant settings, not knowledge integrations. Home (B) is a status dashboard. Agents (C) is used to manage the agents themselves, not the external sources they consume. Billing and usage (E) only manages licenses and consumption. Search (F) controls the search center and vertical search configurations, not external source ingestion.

</details>

### Question 3

Complete: ______ includes signals such as collaboration history, document relevance, and communication frequency that influence Microsoft 365 Copilot responses.

- **A.** Microsoft Copilot Studio
- **B.** Microsoft Graph
- **C.** Microsoft Viva Insights
- **D.** Microsoft Purview

<details>
<summary>Show answer and explanation</summary>

**Correct answer: B**

Microsoft Graph is the layer that connects data and relationships in the work environment: emails, files, chats, meetings, and collaboration patterns. These signals, such as document relevance and communication frequency, feed Microsoft 365 Copilot responses and respect existing permissions. Copilot Studio is used to build agents, Microsoft Viva Insights analyzes well-being and productivity, and Microsoft Purview focuses on compliance and data governance. The correct answer is B.

</details>

### Question 4

Complete the sentence: ______ is a unified enterprise defense suite that coordinates detection, prevention, investigation, and response across endpoints, identities, email, and applications.

- **A.** Microsoft Entra ID Protection
- **B.** Microsoft Entra Conditional Access
- **C.** Microsoft Purview
- **D.** Microsoft Defender XDR

<details>
<summary>Show answer and explanation</summary>

**Correct answer: D**

Microsoft Defender XDR (Extended Detection and Response) is the correct answer because it unifies endpoint, identity, email, and application workloads into a platform that correlates alerts and coordinates automated response. Microsoft Entra ID Protection (A) detects identity risks but is not a full XDR suite. Microsoft Entra Conditional Access (B) enforces access policies based on signals, without investigation and response capabilities. Microsoft Purview (C) focuses on compliance, data governance, and information protection, not threat detection and response.

</details>

### Question 5

You are reviewing security policies as part of a Zero Trust strategy. Which statement accurately describes its principles?

- **A.** Zero Trust improves experience by minimizing authentication requests
- **B.** Zero Trust treats all requests from the corporate network as trusted
- **C.** Zero Trust assumes a breach will occur and verifies every request
- **D.** Zero Trust eliminates the need to periodically review permissions

<details>
<summary>Show answer and explanation</summary>

**Correct answer: C**

Zero Trust is based on three principles: verify explicitly, use least privilege, and assume breach; option C reflects exactly that approach by checking every request and assuming compromise. Option A is incorrect because Zero Trust can increase, not minimize, verification requests. Option B contradicts the model: location on the corporate network no longer grants implicit trust. Option D is false, since periodic permission reviews and least-privilege access are pillars of the model.

</details>

## Continue practicing

- **Full online study guide & flashcards:** [AB-900 Study Guide on PassIT](https://passitstudy.com/en/guides/msft_ab_900/)
- **5 more explained exam questions:** [AB-900 Free Exam Questions](https://passitstudy.com/en/certifications/msft_ab_900/practice/)
- **Free 20-question timed mock (no sign-up):** [Start free AB-900 mock exam](https://passitstudy.com/en/demo/msft_ab_900/#demo)
- **Complete bank (3,392 explained questions, 110 flashcards, 38 cheat-sheet cards, 3 guide chapters, €2.99 one-time, no subscription):** [AB-900 Certification Pack](https://passitstudy.com/en/certifications/msft_ab_900/)

## Disclaimer

Independent exam preparation notes written from public Microsoft exam objectives. Not affiliated with or endorsed by Microsoft. Contains original practice questions, never leaked dumps.
