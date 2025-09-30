# SentientAGI-
flowchart LR
    %% Nodes (participants)
    subgraph Ecosystem["@SentientAGI Ecosystem Build‑Up"]
        direction LR
        MO[Model Owner<br/><i>creator who registers & monetizes</i>]
        MH[Model Host<br/><i>nodes providing compute</i>]
        EU[End User<br/><i>queries Sentient Chat or agents</i>]
        PR[Provera<br/><i>independent verifier of earnings & bounties</i>]
    end

    %% Relationships / data flow
    EU -->|sends query| MO
    MO -->|provides model & monetization rules| MH
    MH -->|executes model on compute| EU
    MO -->|receives revenue| PR
    MH -->|receives compute rewards| PR
    PR -->|verifies & distributes bounties| MO
    PR -->|verifies & distributes bounties| MH

    %% Styling
    classDef participant fill:#f0f8ff,stroke:#2c3e50,stroke-width:2px;
    class MO,MH,EU,PR participant;
