# Hi, I’m Yifan Song

I study computer science at **UW–Madison** and graduate in May 2028. I build backend services in Java and tools that help students study and explore research.

**Seeking a Summer 2027 software engineering internship** · [LinkedIn](https://www.linkedin.com/in/yifan-song-00a500385/)

## Selected projects

### [GreenNote](https://github.com/Evan0571/GreenNote) · Social platform backend

`Java 17` `Spring Boot` `MySQL` `Redis` `RocketMQ`

A delayed message can arrive after someone has already undone a like. GreenNote [versions each user’s reactions to a post](https://github.com/Evan0571/GreenNote#idempotent-message-processing) so retries don’t change the latest count.

In a [local JMeter benchmark](https://github.com/Evan0571/GreenNote#cache-benchmark) with 20 threads repeatedly reading one cached note, adding Caffeine in front of Redis raised median throughput by **73%** across three runs per configuration.

### [Badgers Research Explorer](https://github.com/Evan0571/Badgers_Research_Explorer) · Finding research mentors

`TypeScript` `Next.js` `PostgreSQL` `Supabase`

UW–Madison students can describe a research interest in English or Chinese, compare faculty, and follow citations to the original work. The app shows research fit and recruiting evidence separately.

### Lectry · Lecture recording and study app

`SwiftUI` `TypeScript` `Supabase Edge Functions` `Vitest`

Lectry keeps audio on the device until an upload succeeds. When a transcript is too incomplete to summarize reliably, the app falls back to class notes. The **18 automated tests** cover transcript quality, simulated network interruptions, and worker cleanup.
