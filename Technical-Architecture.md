
## Architecture Diagram

```mermaid
graph TB
    %% External Users
    Users(("Users<br/>(Developers, Mentors,<br/>Organizations)"))
    
    %% Core System
    XPC["XP Catalyst Platform<br/>(Nuxt Web Application)"]
    
    %% Third Party Systems
    subgraph "Third Party Systems"
        direction LR
        Supabase["Supabase<br/>(Auth, Database, Storage)"]
        GitHub["GitHub<br/>(Repository, Activity)"]
        OAuth["OAuth Providers<br/>(Google, GitHub)"]
        Newsletter["Newsletter Provider<br/>(Resend, Behiiv, ...)"]
    end
    
    %% Relationships
    Users -->|"Uses<br/>(HTTPS)"| XPC
    XPC -->|"Stores data,<br/>Authenticates users"| Supabase
    XPC -->|"Fetches repos,<br/>activities"| GitHub
    XPC -->|"Subscribe"| Newsletter
    Supabase -->|"Authenticates<br/>users"| OAuth
```


## Clean Architecture With Nuxt And Layers

Current attempt: staging branch, layers/newsletter folder

### File structure

```
.
├── app
│   ├── app.vue
│   ├── assets
│   ├── components
│   ├── layouts
│   ├── lib
│   ├── pages
│   ├── shared
│   ├── __tests__
│   ├── types
│   └── utils
├── layers
│   └── newsletter
│       ├── components: "dumb"
│       │   └── NewsletterForm.vue
│       ├── composables: Primary Adapter
│       │   └── useNewsletter.ts
│       ├── domain
│       │   ├── entities
│       │   │   └── subscriber.ts
│       │   ├── ports
│       │   │   └── newsletter-repository-interface.ts
│       │   └── usecases
│       │       └── subscribe-use-case.ts
│       ├── nuxt.config.ts
│       ├── pages
│       │   └── newsletter
│       │       ├── index.vue
│       │       └── success.vue
│       ├── repositories: Driven Adapter
│       │   ├── in-memory-newsletter-repository.ts
│       │   ├── newsletter-repository-factory.ts
│       │   └── supabase-newsletter-repository.ts
│       └── __tests__
├── LICENSE.txt
├── nuxt.config.ts
├── package.json
├── playwright.config.ts
├── README.md
├── server
├── tailwind.config.js
├── tsconfig.json
└── vitest.config.ts
```


### Diagram

![20241103-NuxtCleanArchitecture](https://github.com/user-attachments/assets/7e15d91c-1a16-4130-aa9a-47b5a594ed2a)


