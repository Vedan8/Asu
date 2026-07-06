# ASU Next-DX Project Architecture Flow

> Generated flow diagram for the Nuxt 4 application. View this file in any Markdown viewer that supports Mermaid (GitHub, VS Code, etc.).

---

## 1. High-Level Overview

```mermaid
flowchart TB
    subgraph Build["🔧 Build Pipeline"]
        A[ASUO CMS API<br/>(Drupal)] -->|Fetch Partners| B[scripts/partners/index.js]
        B -->|Generate JSON| C[content/*.json]
        C -->|Aggregate| D[content/allCourses/data.json]
        E[scripts/index.js] -->|Runner| B
        F[data/partner-template.json] --> G[Partner Template Data]
    end

    subgraph App["🚀 Nuxt 4 App (SSR/SSG)&quot;]
        H[nuxt.config.ts] --> I[Pages / Routes]
        I --> J[Components]
        I --> K[Plugins]
        K --> L[Client-side Services]
    end

    subgraph Deploy["📦 Deployment&quot;]
        M[Static Generation<br/>nuxt generate] --> N[.output/public]
        N --> O[ASU Hosting/CDN]
    end

    Build --> App
    App --> Deploy

    style Build fill:#e1f5e1,stroke:#333,stroke-width:2px
    style App fill:#e3f2fd,stroke:#333,stroke-width:2px
    style Deploy fill:#fff3e0,stroke:#333,stroke-width:2px
```

---

## 2. Page Routing & Data Flow

```mermaid
flowchart LR
    subgraph Routes["🗺️ Pages / Routes&quot;]
        direction TB
        P1[index.vue<br/>RFI Landing / Spinner]:::page
        P2[alliance-partner.vue<br/>Generic Partner Page]:::page
        P3[[slug].vue<br/>Dynamic Partner Page]:::page
        P4[chat.vue<br/>Chat Page]:::page
        P5[error.vue<br/>Error Page]:::page
        P6[preview.vue<br/>Preview Page<br/>Prerender: false]:::page
    end

    subgraph DataSources["📂 Data Sources&quot;]
        D1[content/allCourses/data.json<br/>Partner Course Data]:::data
        D2[data/partner-template.json<br/>Template Copy]:::data
        D3[localStorage<br/>NEXT-ASU-EDU]:::data
    end

    subgraph Components["🧩 Reusable Components&quot;]
        C1[BaseHeader]:::component
        C2[PartnerTemplate]:::component
        C3[Hero]:::component
        C4[BaseFooter]:::component
    end

    P3 -->|Loads| D1
    P3 -->|Renders| C2
    P2 -->|Uses| D2
    P2 -->|Renders| C2
    P1 -->|Fetches via API| RFI[ASUO RFI API]
    P1 -->|Redirects to| P3
    C2 -->|Contains| C1
    C2 -->|May contain| C3

    style P1 fill:#ffebee
    style P2 fill:#e8f5e9
    style P3 fill:#e3f2fd
    style P4 fill:#fff9c4
    style P5 fill:#f3e5f5
    style P6 fill:#fce4ec

    classDef page fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#000
    classDef data fill:#f1f8e9,stroke:#558b2f,stroke-width:2px,color:#000
    classDef component fill:#fff3e0,stroke:#e65100,stroke-width:2px,color:#000
```

---

## 3. Component Hierarchy (Partner Page Flow)

```mermaid
flowchart TB
    subgraph PageLayout[&quot;📄 Page Layout (Partner Layout)&quot;]
        L1[layouts/Partner.vue] --> L2[BaseHeader.vue]
        L1 --> L3[&lt;slot /&gt;]
        L1 --> L4[BaseFooter.vue]
    end

    subgraph PartnerContent[&quot;🎨 Partner Page Content&quot;]
        L3 --> PT[PartnerTemplate.vue]
        PT --> PT1[Hero Section]
        PT --> PT2[Resources / Downloads]
        PT --> PT3[What to Expect List]
        PT --> PT4[Questions Answered]
        PT --> PT5[Apply Now Modal<br/>rds-modal]
    end

    subgraph Actions[&quot;⚡ User Actions &amp; Tracking&quot;]
        PT2 --> A1[Analytics Composable<br/>@rds-vue-ui/analytics-gs-composable]
        PT4 --> A2[InSync Chatbot<br/>$insyncChat]
        PT5 --> A3[GTM Events]
    end

    style L1 fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style PT fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
```

---

## 4. Build-Time Content Generation Flow

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Node as Node Script
    partnerService as Partner Service
    cms as ASUO CMS (Drupal)
    json as content/*.json

    Dev->>Node: yarn build-staging-content
    Note over Node: scripts/index.js
    Node->>partnerService: Init Partners Script
    partnerService->>cms: GET /api/partners?offset={n}&limit={m}
    cms-->>partnerService: JSON API Response
    partnerService->>partnerService: Map to Partner Instance
    partnerService->>json: Write {partner}.json
    partnerService->>json: Write data.json (aggregate)
    Note over json: content/allCourses/data.json

    alt Production Build
        Dev->>Node: yarn build-bitbucket-prod
        Node->>partnerService: Init with prod env
        partnerService->>cms: GET Production CMS API
    end
```

---

## 5. Runtime Application Data Flow

```mermaid
flowchart LR
    subgraph Client[&quot;🖥️ Browser (Client)&quot;]
        U[User] -->|Visits| R1[/partner-slug/]
        U -->|Visits| R2[/alliance-partner/]
        U -->|Visits| R3[/?rfi_id=XXX]
    end

    subgraph NuxtApp[&quot;⚙️ Nuxt 4 Runtime&quot;]
        R1 -->|Dynamic Route| Dyn[pages/[slug].vue]
        Dyn -->|Fetch| D1[content/allCourses/data.json]
        Dyn -->|Renders| C1[PartnerTemplate]

        R2 -->|Static Route| Stat[pages/alliance-partner.vue]
        Stat -->|Uses| D2[data/partner-template.json]
        Stat -->|Renders| C1

        R3 -->|Query Params| Idx[pages/index.vue]
        Idx -->|Axios| API[ASUO RFI API]
        Idx -->|Stores| LS[localStorage]
        Idx -->|Redirects| R1
    end

    subgraph ThirdParty[&quot;🔗 Third-Party Services&quot;]
       三生[ASUO RFI API]
        GTM[Google Tag Manager]
        Chat[InSync Chatbot]
        RDS[RDS Vue UI Header/Footer]
    end

    style U fill:#e3f2fd
    style Dyn fill:#e8f5e9
    style Stat fill:#fff9c4
    style C1 fill:#fce4ec
```

---

## 6. Testing Architecture

```mermaid
flowchart TB
    subgraph Tests[&quot;🧪 Testing Layers&quot;]
        direction TB

        Unit[Unit Tests<br/>Vitest]:::unit
        NuxtComp[Nuxt Component Tests<br/>Vitest + @nuxt/test-utils]:::nuxt
        E2E[E2E Tests<br/>Playwright]:::e2e

        Unit --> Utils[utils/urlTempalte.ts]
        Unit --> TS[TypeScript Types]

        NuxtComp --> Components[Vue Components<br/>Header / Footer / Hero]
        NuxtComp --> Pages[Page Rendering<br/>with happy-dom]

        E2E --> Specs[User Journeys<br/>Homepage → Partner]
        E2E --> Fixtures[Test Fixtures<br/>test/e2e/fixtures]
    end

    subgraph CI[&quot;🔄 CI / Bitbucket Pipelines&quot;]
        Build[Build Step] --> Lint[ESLint + Prettier]
        Lint --> TestRun[Test Execution]
        TestRun -->|Success| Deploy[Deploy to ENV]
    end

    style Unit fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    style NuxtComp fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style E2E fill:#fce4ec,stroke:#c62828,stroke-width:2px

    classDef unit fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#000
    classDef nuxt fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#000
    classDef e2e fill:#fce4ec,stroke:#c62828,stroke-width:2px,color:#000
```

---

## 7. Technology Stack

```mermaid
mindmap
  root((ASU Next-DX))
    Frontend
      Vue 3
      Nuxt 4
      TypeScript
      Bootstrap 5
      SCSS
    UI Library
      rds-vue-ui
      rds-theme-base
      rds-modal
      analytics-gs-composable
    Data / Content
      Nuxt Content @3
      JSON Static Files
      ASUO CMS API
    Testing
      Vitest
      Vue Test Utils
      Playwright
      Coverage v8
    Tooling
      ESLint
      Prettier
      Husky
      Commitlint
      Yarn
    Deployment
      Static Generation
      Bitbucket Pipelines
```
