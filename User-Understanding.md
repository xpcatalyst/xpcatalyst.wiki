
## Personas

| 👨🏿‍💻  Saad     | Junior Developer, 28y, Nigeria                                                                                         |
| --------------- | ---------------------------------------------------------------------------------------------------------------------- |
| **Background**  | Recently graduated from a bootcamp, in professional retraining after 5 years in pharmacy                               |
| **Needs**       | • First tech job opportunity<br>• Skill improvement<br>• Professional networking<br>• Portfolio development            |
| **Pain Points** | • Financial constraints (family)<br>• Limited time (2 months)<br>•Limited professional connections<br>• Experience gap for entry-level positions<br>• Lack of real-world project experience                                                     |
| **Gains**       | • Technical skills growth<br>• LinkedIn recommendations<br>• GitHub portfolio & activity<br>• Professional connections |
| **Contributes** | • Technical articles<br>• Project feedback<br>• Peer collaboration<br>• User testing                                   |


| 👩‍🏫 Sofia | Senior Developer > Mentor, 42y, Urkaine |
|----------------|-----------------------------------------|
| **Seeks** | • Knowledge sharing<br>• Leadership growth<br>• Personal project development<br>• Professional visibility |
| **Faces** | • Very limited time availability |
| **Gains** | • GitHub recognition<br>• Educational perks<br>• Sponsorship opportunities<br>• Leadership experience |
| **Contributes** | • 30min/week mentoring<br>• Technical guidance<br>• Architecture review<br>• Project management support <br>• Propose a community projects |


| 👨🏾‍💼 Valentin | NGO Leader, 48y, France                                                                       |
| ----------------- | ------------------------------------------------------------------------------------ |
| **Seeks**         | • Bird tracking application<br>• Digital transformation<br>• Cost-effective solution |
| **Faces**         | • Limited budget<br>• Minimal technical knowledge                                    |
| **Gains**         | • Custom application<br>• Tech industry connections<br>• Digital expertise           |
| **Contributes**   | • Professional recommendations<br>• Platform sponsorship<br>• Real-world use cases   |


| 👨🏿‍💻👩🏼‍💻👩‍💻  Fastify     | Open source dev team                                                                                        |
| --------------- | ---------------------------------------------------------------------------------------------------------------------- |
| **Needs**       | • Demo/Showcase project for Fastify <br>• Create a React SPA with vite/fastify |
| **Pain Points** | • https://github.com/fastify/demo/issues                                                |
| **Gains**       | • Demo project for Fastify |
| **Contributes** | • Expert Feedbacks  <br>•Code Architecture  <br>• Technical Articles |


## Use Cases

### Actors
```mermaid
graph 
Visitor["𖨆 Visitor"]
User["𖨆 User"] --> Visitor
Owner["𖨆 Owner"] --> User
Member["𖨆 Member"] --> User
```

### Visitor

```mermaid
graph LR
    Visitor["Visitor"]
    
    subgraph "XP Catalyst - Web App"
		 Subscribe("Subscribe to Newsletter")
        Browse("Browse Projects")
        Filter("Filter Projects")
        Register("Register")
        Share("Share to Social")
    end
    
    Visitor --> Subscribe & Browse & Filter & Register & Share
```

### User

```mermaid
graph LR
    User["User"]
    
    subgraph "XP Catalyst - Web App"
        Login("Log in")
        Logout("Log out")
        Profile("Manage Profile")
        Join("Join Project")
        Submit("Submit Project")
        Like("Like Project")
    end
    
    User --> Login & Logout & Profile & Join & Submit & Like
```

### Team Member

```mermaid
graph LR
    Member["Team Member"]
    
    subgraph "XP Catalyst - Web App"
        Review("Review Work")
        Share("Share Experience")
        Request("Request Mentor Review")
        Feedback("Provide Feedback")
        Track("Track Tasks")
    end
    
    Member --> Review & Share & Request & Feedback & Track
```

### Project Owner

```mermaid
graph LR
    Owner["Project Owner"]
    
    subgraph "XP Catalyst - Web App"
        Create("Create Project")
        Invite("Invite Members")
        Assign("Assign Tasks")
        Milestone("Manage Milestones")
        Complete("Complete Project")
    end
    
    Owner --> Create & Invite & Assign & Milestone & Complete
```
