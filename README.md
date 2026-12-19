<p align="center">
  <a href="https://omshewalegit.github.io/">
    <picture>
      <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/omshewalegit/omshewalegit/main/assets/mumbai-mobile.svg">
      <img width="100%" src="https://raw.githubusercontent.com/omshewalegit/omshewalegit/main/assets/mumbai.svg" alt="Om Shewale · Java Full Stack and Applied AI · Mumbai, India">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://omshewalegit.github.io/"><strong>Portfolio</strong></a> ·
  <a href="https://omshewalegit.github.io/#ask">Ask Om</a> ·
  <a href="https://omshewalegit.github.io/Om_Shewale_Resume.pdf">Résumé</a> ·
  <a href="https://www.linkedin.com/in/om-shewale-041a1931a/">LinkedIn</a>
</p>

I'm Om, a final-year engineering student at **VJTI Mumbai** and an incoming **Software Development Engineer at Axis Bank**.

I build **Spring Boot** APIs and **React** apps. During my [internship at Pidilite](https://omshewalegit.github.io/#pidilite), I worked on an AI assistant for employees. I used Qdrant and FastAPI to find the policy passages that answer a question.

### Can one tenant use up another’s quota?

Two tenants share [Gatekeeper](https://github.com/omshewalegit/Gatekeeper), my Java API gateway prototype. In this demo, Atlas sends four requests in a minute. Then Banyan sends one.

<p>
  <a href="https://omshewalegit.github.io/#gateway-demo">
    <picture>
      <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/omshewalegit/omshewalegit/main/assets/limits-mobile.svg">
      <img width="100%" src="https://raw.githubusercontent.com/omshewalegit/omshewalegit/main/assets/limits.svg" alt="The demo allows three requests per minute. Atlas gets HTTP 429 on its fourth request. Banyan's first request goes through with two left.">
    </picture>
  </a>
</p>

Atlas gets a `429` on request four. Banyan gets through because I key each Redis counter by **tenant, route and client IP**. A [Lua script in the Java service][limiter] sets the expiry only on the first request, so retries can’t extend the window.

**[Try the simulator](https://omshewalegit.github.io/#gateway-demo)** → Click **Send four**, switch to **Banyan**, then click **Send request**.

### More projects

| Project | How it works |
| :--- | :--- |
| **[ResuMint](https://github.com/omshewalegit/ResuMint-Backend)** | Tailor a résumé with Spring AI in the [React editor](https://github.com/omshewalegit/ResuMint-Frontend). Restoring a draft [creates a new revision][restore] and preserves later edits. |
| **[LexGuard](https://github.com/omshewalegit/LexGuard)** | A [six-stage LangGraph workflow][pipeline] pairs each risk with its original contract clause so you can check the AI’s interpretation. |
| **[MailCraft](https://github.com/omshewalegit/MailCraft-extension)** | A [Spring Boot service][reply] asks Gemini for a reply in your chosen tone. You can [edit the draft in Gmail][compose] before sending. |
| **[NEP Generate](https://github.com/omshewalegit/NEP_TIMETABLE)** | A two-hour lab can clash in its second hour. The [Python scheduler][schedule] checks room, faculty and student conflicts across both slots. |

### Explore the stack

Pick a technology to see where I used it, or visit my [LeetCode profile](https://leetcode.com/u/Om_Shewale/).

<p align="center">
  <a href="https://github.com/omshewalegit/Gatekeeper/blob/b8641684b2d5b5277f08b560ef6b56be8b99a272/smart-gateway-service/src/main/java/in/backend/gatekeeper/gateway/service/GatewayService.java"><img src="https://raw.githubusercontent.com/omshewalegit/omshewalegit/main/assets/stack/java.svg" alt="Java" title="Java · Follow the request checks" width="66"></a>
  <a href="https://github.com/omshewalegit/ResuMint-Backend/blob/78299a03f7ed69e17320d8fd44a2a99186979f36/resume-ai-backend/src/main/java/com/resume_ai_backend/service/AiServiceImpl.java"><img src="https://raw.githubusercontent.com/omshewalegit/omshewalegit/main/assets/stack/spring.svg" alt="Spring AI" title="Spring AI · See how the résumé prompts work" width="66"></a>
  <a href="https://github.com/omshewalegit/ResuMint-Frontend/blob/eb555bec3a271ac7475f46591a9b6ddaf4f8fd1c/src/pages/BuilderPage.jsx"><img src="https://raw.githubusercontent.com/omshewalegit/omshewalegit/main/assets/stack/react.svg" alt="React" title="React · Explore the résumé editor" width="66"></a>
  <a href="https://github.com/omshewalegit/NEP_TIMETABLE/blob/76a5a2d2ef3744fb61df32ec9e2c13a51333b198/Backend/genetic_algorithm.py"><img src="https://raw.githubusercontent.com/omshewalegit/omshewalegit/main/assets/stack/python.svg" alt="Python" title="Python · Read the timetable optimizer" width="66"></a>
  <a href="https://github.com/omshewalegit/NEP_TIMETABLE/blob/76a5a2d2ef3744fb61df32ec9e2c13a51333b198/Backend/api.py"><img src="https://raw.githubusercontent.com/omshewalegit/omshewalegit/main/assets/stack/fastapi.svg" alt="FastAPI" title="FastAPI · Explore the scheduling API" width="66"></a>
  <a href="https://github.com/omshewalegit/LexGuard/blob/af9821449e19792dbb103f8ef6a9175be49011a4/agents/pipeline.py"><img src="https://raw.githubusercontent.com/omshewalegit/omshewalegit/main/assets/stack/langgraph.svg" alt="LangGraph" title="LangGraph · Follow a contract through the graph" width="66"></a>
  <a href="https://github.com/omshewalegit/Gatekeeper/blob/b8641684b2d5b5277f08b560ef6b56be8b99a272/smart-gateway-service/src/main/java/in/backend/gatekeeper/gateway/service/RateLimitService.java"><img src="https://raw.githubusercontent.com/omshewalegit/omshewalegit/main/assets/stack/redis.svg" alt="Redis" title="Redis · Read the atomic counter script" width="66"></a>
  <a href="https://github.com/omshewalegit/Gatekeeper/blob/b8641684b2d5b5277f08b560ef6b56be8b99a272/api-management-service/src/main/java/in/backend/gatekeeper/management/event/GatewayConfigurationKafkaPublisher.java"><img src="https://raw.githubusercontent.com/omshewalegit/omshewalegit/main/assets/stack/apachekafka.svg" alt="Kafka" title="Kafka · See how route updates are published" width="66"></a>
</p>

---

I've mentored juniors in [Java workshops at VJTI](https://omshewalegit.github.io/#vjti). Outside of code, I'm up for a game of table tennis, a weekend trek or a good movie recommendation. **[Say hello](mailto:shewaleom2@gmail.com)**

[limiter]: https://github.com/omshewalegit/Gatekeeper/blob/b8641684b2d5b5277f08b560ef6b56be8b99a272/smart-gateway-service/src/main/java/in/backend/gatekeeper/gateway/service/RateLimitService.java#L29-L52
[restore]: https://github.com/omshewalegit/ResuMint-Backend/blob/78299a03f7ed69e17320d8fd44a2a99186979f36/resume-ai-backend/src/main/java/com/resume_ai_backend/service/ResumeServiceImpl.java#L164-L183
[pipeline]: https://github.com/omshewalegit/LexGuard/blob/af9821449e19792dbb103f8ef6a9175be49011a4/agents/pipeline.py#L390-L406
[reply]: https://github.com/omshewalegit/MailCraft-backend/blob/91b369ed9c54249e85dae5ffda6cac32c4147456/email-writer-sb/src/main/java/com/email_writer_sb/EmailGeneratorService.java#L129-L142
[compose]: https://github.com/omshewalegit/MailCraft-extension/blob/5041854b5024593c74bfd3cf263478dd6364d322/content-script.js#L188-L201
[schedule]: https://github.com/omshewalegit/NEP_TIMETABLE/blob/76a5a2d2ef3744fb61df32ec9e2c13a51333b198/Backend/genetic_algorithm.py#L294-L328
