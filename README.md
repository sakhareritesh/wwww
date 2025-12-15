flowchart TD
    A[User Accesses Web App<br/>(Next.js Frontend)]
    B[Authentication<br/>(NextAuth.js)]
    C{Login Successful?}
    D[Show Login / Error]
    E[Fetch User Profile & Interests]
    F[Content Curation Engine]
    G[Personalized Content Feed]
    H[User Interaction]
    I[Behavior Tracking Service]
    J{User Action}
    K[Donation Flow]
    L[Participation Flow]
    M[Payment Gateway<br/>(Razorpay / Stripe)]
    N[Webhook Verification]
    O[Donation Recorded]
    P[Participation Recorded]
    Q[Notification Service<br/>(Email / WhatsApp)]
    R[Database<br/>(Users, Content, Logs)]
    S[Admin Dashboard]
    T[Analytics & Reports]
    U[Security & Monitoring<br/>(Cloudflare, Logs)]

    A --> B
    B --> C
    C -- No --> D
    C -- Yes --> E
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J

    J -- Donate --> K
    K --> M
    M --> N
    N --> O
    O --> Q

    J -- Participate --> L
    L --> P
    P --> Q

    O --> R
    P --> R
    I --> R
    E --> R

    R --> T
    S --> T

    A --> U
    B --> U
    M --> U
# wwww
