## 45-Minute Presentation & Demo Structure

A demo-driven talk works best when each conceptual block ends with a short, focused live action (3–5 minutes) rather than a single 20-minute demo at the end. Keep slides sparse and use your Obsidian notes as a live speaker guide and runbook.

### 1. Opening & What Apache APISIX Is (~5 min)

- **Topics:** Problem with edge/microservice traffic (routing, auth, rate limiting, observability), what Apache APISIX is (NGINX + OpenResty/Lua foundation, cloud-native, dynamic configuration).
    
- **Demo Beat 1 (2 min):** Spin up a minimal local APISIX stack (e.g., Docker Compose) and show a baseline request passing through a route to an upstream service.
    
### 2. Architecture & Data/Control Plane Flow (~8 min)

- **Topics:** Data plane vs. control plane, configuration store (`etcd` in standard setups), dynamic routing and plugin hot-reloading without restarts.
    
- **Demo Beat 2 (3 min):** Add or update a route dynamically via the Admin API (or declarative config) and show traffic shifting immediately with zero downtime.
    

### 3. Deployment Modes & Topology (~7 min)

- **Topics:** Traditional mode, decoupled mode, standalone mode (YAML/file-driven), and roles beyond a classic API gateway (Kubernetes Ingress controller, service mesh sidecar).
    
- **Demo Beat 3 (2–3 min):** Show the config files or deployment layout you chose for the demo (for example, standalone YAML vs. `etcd`-backed setup) and explain why it fits your environment.
    

### 4. Core Traffic Control, Security & Plugins (~12 min)

- **Topics:** Authentication/authorization, traffic shaping (rate limiting, circuit breaking, retries), canary/blue-green traffic splitting, and extending behavior with built-in plugins or external plugin runners (Go, Python, Java, Node.js).
    
- **Demo Beat 4 (6–7 min, split into 2–3 mini-demos):**
    
    - Apply a rate-limit or auth plugin and test rejected vs. allowed requests.
        
    - Configure weighted traffic split (canary routing) between two upstream versions and send repeated requests to show the split.
        
    - Optionally show a custom/external plugin or dashboard view if relevant.
        

### 5. Operations, Trade-offs & Q&A (~13 min)

- **Topics:** Observability (metrics/logs/tracing), when APISIX is a strong fit vs. when simpler proxies or a full service mesh make more sense, open-source vs. enterprise/cloud offerings, followed by live Q&A (~5–7 min).
    
- **Demo Beat 5 (2–3 min):** Show metrics/logs or clean up/reset the demo state while answering architecture and production questions.
    

## Organizing the Obsidian Folder

Keep everything in one dedicated folder (or small vault) so both of you can read the script and run the exact commands without hunting around:

  

- `00-Overview.md` — Goal, target audience, 45-minute timing table.
    
- `01-Section-1-Intro.md` — Talking points, slide prompts, and Demo Beat 1 commands.
    
- `02-Section-2-Architecture.md` — Architecture notes, mental model, and Demo Beat 2 commands.
    
- `03-Section-3-Deployment-Modes.md` — Mode comparisons and Demo Beat 3 setup.
    
- `04-Section-4-Features-and-Plugins.md` — Feature notes and step-by-step Demo Beat 4 scripts.
    
- `05-Section-5-Wrapup-and-QA.md` — Key takeaways, trade-offs, and anticipated questions.
    
- `demo/` — Your Docker Compose / YAML configs, sample requests (`curl` / HTTP files), and reset scripts.
    
- `assets/` — Diagrams or screenshots if you embed any locally.
    
