  [PDF plans]   [Address]
       │            │
       ▼            ▼
   Plan Parser   Parcel Resolver
       │            │
       └──────┬─────┘
              ▼
         Plan State
       (structured JSON)
              │
              ▼
     Code Retriever ──► Vector DB (4-layer code stack)
              │
              ▼
     Dimension Verifier
              │
              ▼
     Code Comparator (Claude reasoning)
              │
              ▼
     Report Generator
              │
              ▼
   LADBS-style correction list
