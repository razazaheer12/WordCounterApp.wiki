# Welcome to the WordCounterApp wiki!


flowchart TD
    A[User Opens App] --> B[User Types or Pastes Text]
    B --> C{Is Text Empty?}
    C -- Yes --> D[Show Warning or Disable Button]
    C -- No --> E[Count Words, Characters, Lines]
    E --> F[Update Result Panel in UI]
    F --> G[Allow Clear or Copy Actions]
    G --> H[Optional: Save Input or Output]