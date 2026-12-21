# Abhinav Sharma

**Backend and AI.** Final year of an Integrated Masters at IIITM Gwalior, graduating 2027.

I work on the server side, and the parts I like are the ones that have to hold when something goes wrong: a cancelled job that leaves its child processes running, a parser that has to accept a new keyword, a schema change that quietly breaks the services downstream of it. Most of what I know came from reading other people's code in open source and then sending a fix.

Top 10, Flipkart Grid 6.0 · SIH 2025 finalist · LFX 2025 mentee with the Krkn team at CNCF

[![LinkedIn](https://img.shields.io/badge/LinkedIn-abhinavs1920-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/abhinavs1920)
[![Email](https://img.shields.io/badge/email-abhinavs1920bpl%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:abhinavs1920bpl@gmail.com)
[![LeetCode](https://img.shields.io/badge/LeetCode-abhinavs1920-FFA116?style=flat-square&logo=leetcode&logoColor=white)](https://leetcode.com/abhinavs1920)
[![Codeforces](https://img.shields.io/badge/Codeforces-pupil-1F8ACB?style=flat-square&logo=codeforces&logoColor=white)](https://codeforces.com/profile/abhinavs1920s)
[![Medium](https://img.shields.io/badge/Medium-%40abhinavs1920-000000?style=flat-square&logo=medium&logoColor=white)](https://medium.com/@abhinavs1920)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-F38020?style=flat-square&logo=cloudflare&logoColor=white)

## What I'm building

**[Mezzo](https://mezzo.abxh1920.workers.dev/)** - everyone in a flat hunt adds one thing, their office. Mezzo draws a single circle that contains all of them and shows what falls inside, so a group can settle where to live on a map instead of in a group chat. Runs on Cloudflare Workers with D1, OpenFreeMap for tiles and OpenRouteService for the commute numbers.

**[Impact Gate](https://impactgate.in)** - takes an OpenAPI change and checks it against the code that actually consumes the API, so a breaking change shows up before merge and not in production. Warn-only on purpose: every finding carries its source and how sure it is. API Flows, PR Impact, Retirement Radar, and runtime data.

## Merged upstream

| Project | PR | What changed |
| --- | --- | --- |
| Meta · lexical | [#9365](https://github.com/facebook/lexical/pull/9365) | Optional `$disableMenuFor` predicate so auto-embed menus can opt out |
| AWS · powertools-lambda-python | [#8573](https://github.com/aws-powertools/powertools-lambda-python/pull/8573) | `Depends()` injection in function-based middleware |
| Netflix · dgs-codegen | [#984](https://github.com/Netflix/dgs-codegen/pull/984) | Escaped comparison delimiters in generated JavaDoc |
| Meta · submitit | [#1824](https://github.com/facebookincubator/submitit/pull/1824), [#1825](https://github.com/facebookincubator/submitit/pull/1825) | LocalExecutor cancellation leaving children running; CommandFunction env replacement |
| boa (JS engine in Rust) | [#4649](https://github.com/boa-dev/boa/pull/4649), [#4841](https://github.com/boa-dev/boa/pull/4841) | Parser support for `using` / `await using`; monotonic `StdClock` |
| CNCF · krkn-chaos | 9 merged | kubevirt VM outages, node targeting in hog scenarios, RBAC configs, an Attach race fix |

<details>
<summary>All nine in krkn-chaos</summary>

- [krkn#816](https://github.com/krkn-chaos/krkn/pull/816) - trigger kubevirt VM outages
- [krkn#831](https://github.com/krkn-chaos/krkn/pull/831) - node-name support in hog scenarios
- [krkn#812](https://github.com/krkn-chaos/krkn/pull/812) - privileged and non-privileged RBAC configurations
- [krkn#810](https://github.com/krkn-chaos/krkn/pull/810) - broken contribution link in the README
- [krknctl#140](https://github.com/krkn-chaos/krknctl/pull/140) - race condition in Attach for the Docker and Podman orchestrators
- [website#66](https://github.com/krkn-chaos/website/pull/66) - RBAC documentation
- [website#68](https://github.com/krkn-chaos/website/pull/68) - kubevirt outage scenario docs
- [website#166](https://github.com/krkn-chaos/website/pull/166) - blog post on writing custom chaos scenarios
- [website#577](https://github.com/krkn-chaos/website/pull/577) - blog post on the Resiliency Scoring feature

</details>

## Open right now

- Netflix · zuul [#2240](https://github.com/Netflix/zuul/pull/2240) - documenting and testing the header validation dependency of framing enforcement
- zitadel [#13324](https://github.com/zitadel/zitadel/pull/13324) - return a validation error when the password is too long
- opentelemetry-collector-contrib [#54772](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/54772) - keep files from other groups when one group matches none

## What I'm looking for

A six-month backend or AI engineering internship, or a fresh-grad SDE1 role, starting January 2027. [Resume](https://drive.google.com/file/d/1NUG7LXV-_Hy2b435tbYrlvrQAVc7SqZ2/view), or mail me at the address above.

## Elsewhere

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=abhinavs1920&show_icons=true&hide_border=true&theme=github_dark&count_private=true">
  <img alt="Abhinav's GitHub stats" src="https://github-readme-stats.vercel.app/api?username=abhinavs1920&show_icons=true&hide_border=true&count_private=true">
</picture>
