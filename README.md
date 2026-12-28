<a href="https://nikhilkulkarni1755.com"><picture><source media="(prefers-reduced-motion: reduce)" srcset="./station.png"><img src="./station.svg" alt="Pixel art of a small ship pulsing its thrusters towards a space station at sunrise, as an astronaut on a robotic arm reaches out to catch it" width="100%"></picture></a>

# Nikhil Kulkarni

AI engineering and MLOps. I build inference infrastructure and agent-native tools.

SF Bay Area, CA · [nikhilkulkarni1755.com](https://nikhilkulkarni1755.com) · [Resume](https://drive.google.com/file/d/1lEbvJPA_pyGYIsArTv9l0f1p0aD72H49/view?usp=sharing)

---

## Building

| Project | What it is |
| --- | --- |
| **[Iridium](https://iridiumhqmcp.com)** | Connect Claude or ChatGPT to your LinkedIn. Your agent reads profiles and posts, then drafts the comments, replies, and connection requests - and nothing sends until you approve it. This MCP Server was demo'd at WorkOS Demo Night. Perfect for people hiring and people jobseeking |
| **[vLLM on EKS](https://github.com/nikhilkulkarni1755/vllm-eks-deployment)** | Multi-tenant GPU inference on a hard two-A10G budget. 2 Versions - Multimodel (each GPU hosts one model) vs Monomodel (scaling). Rebuilt on real scale-out, held under two-hour soaks. |

### Iridium in action

| 450 requests, 4 that matter | Met 3 people, connected with all 3 |
| :---: | :---: |
| <picture><source media="(prefers-reduced-motion: reduce)" srcset="./iridium-requests.png"><img src="./iridium-requests.avif" alt="Claude finds the 4 people worth accepting among 450 LinkedIn requests, then accepts them" width="270"></picture> | <picture><source media="(prefers-reduced-motion: reduce)" srcset="./iridium-mixer.png"><img src="./iridium-mixer.avif" alt="Claude sends personal connection requests to three people met at a mixer" width="270"></picture> |
| [Watch with sound](https://www.youtube.com/watch?v=kQ_4D8_zZBM) | [Watch with sound](https://www.youtube.com/watch?v=WXAE-xAiUck) |

Demo account, fictional people. [See the full 4-minute demo](https://github.com/nikhilkulkarni1755/iridium-linkedin-agent#demo).

## Open source

| Repo | Contribution |
| --- | --- |
| [vllm-project/vllm](https://github.com/vllm-project/vllm/pulls?q=is%3Apr+author%3Anikhilkulkarni1755) | Plamo2 crashed loading on transformers v5 because `_tied_weights_keys` had quietly changed from a list to a dict — the kind of upstream break that only surfaces in someone else's model runner. **1 merged**. |
| [sgl-project/sglang](https://github.com/sgl-project/sglang/pull/32977) | Batching embedding requests silently dropped their priority, so scheduling order stopped meaning anything once the batcher ran. Carried priority through the batch. **1 merged**. |
| [ax-platform/ax-agent-studio](https://github.com/ax-platform/ax-agent-studio/pulls?q=is%3Apr+author%3Anikhilkulkarni1755) | Built integrated auth and the agent monitoring dashboard, then fixed a long-polling message-format mismatch that stalled the loop. **2 merged**. |

## Smaller Interesting Tools

- **[Terminal Tweet](https://github.com/nikhilkulkarni1755/twitter-oauth2)** — post to X from your terminal. OAuth 2.0 PKCE, media uploads over OAuth 1.0a, and a server mode so agents can call it.
- **[agent-tutorial](https://github.com/nikhilkulkarni1755/agent-tutorial)** — a coding agent in Node.js, following Adam Wathan's tweet and the ampcode post, with logging added so you can watch it think.
- **[finetuned-t5](https://github.com/nikhilkulkarni1755/finetuned-t5-tokenizer)** — T5-small finetuned on 280+ examples across 12 STEM fields to turn scrappy project notes into resume bullets. Trains in 15 minutes on a 4060.

## Certifications

| AWS DevOps Engineer – Professional | AWS Developer Associate | AWS Cloud Practitioner |
| :---: | :---: | :---: |
| <a href="https://www.credly.com/badges/9cbb98e9-0ea9-4b52-979e-b4a966e1dae8/public_url"><img src="./aws-certified-devops-engineer-professional.png" alt="AWS Certified DevOps Engineer – Professional" width="110"></a> | <a href="https://www.credly.com/badges/b4223c18-fc3a-41dd-a26f-b322dca665e9/public_url"><img src="./aws-certified-developer-associate.png" alt="AWS Certified Developer Associate" width="110"></a> | <a href="https://www.credly.com/badges/e8e133fc-b578-4d2c-b431-b92570de9597/public_url"><img src="./aws-certified-cloud-practitioner.png" alt="AWS Certified Cloud Practitioner" width="110"></a> |

## Before this

Two years of frontend at Google, via Tata Consultancy Services. Rutgers CS, 2021. Shipped [The Progress App](https://apps.apple.com/us/app/the-progress-app/id6503723392) to the iOS App Store.

---

[LinkedIn](https://linkedin.com/in/nikhilkulkarni1755) · [X](https://x.com/nsk1755) · [Medium](https://medium.com/@nikhilkulkarni1755/list/software-development-521666c6ad58) · [nikhilkulkarni1755@gmail.com](mailto:nikhilkulkarni1755@gmail.com)
