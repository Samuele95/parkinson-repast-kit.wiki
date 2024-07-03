## Model Logic
The model includes several agents and their interactions:
- **Neurons:** Produce dopamine, can degenerate, interact with Lewy bodies, request mitochondria from astrocytes.
- **Astrocytes:** Support neurons by transferring mitochondria, can be deactivated by pro-inflammatory cytokines.
- **Microglia:** Produce cytokines in response to Lewy bodies, participate in inflammatory responses.
- **Cytokines:** Interact with neurons, astrocytes, and microglia, influencing their states.
- **Mitochondria:** Produce dopamine within neurons, can be transferred between neurons, destroyed under stress.

## Formal Model Description
PRKModel uses a combination of S[b] Calculus and Ambient Calculus to formally describe the interactions and behaviors of the agents. This approach captures both the discrete state transitions and the spatial relationships among agents, ensuring a comprehensive and precise simulation of Parkinson's disease progression.

### Neuron Agent

#### S[b] Calculus

- **States:**
  - Healthy (H)
  - Degenerating (D)
  - Dead (X)

- **Transitions:**
  - $H \xrightarrow{L} D$: Neuron transitions from Healthy to Degenerating upon interaction with a LewyBody.
  - $D \xrightarrow{L \\& -dopamine} X$: Degenerating Neuron transitions to Dead upon sustained low dopamine levels and accumulation of LewyBodies.
  - $H/D \xrightarrow{inflammatory} X$: Neuron transitions to Dead due to severe inflammatory response.
  - $D \xrightarrow{regeneration} H$: Degenerating Neuron transitions back to Healthy if regenerative conditions are met.
  - $H \xrightarrow{mito\_request} H'$: Healthy Neuron requests mitochondria from astrocytes when energy levels are low.

#### Ambient Calculus

- **Ambients:**
  - `[Healthy].Neuron` represents a healthy neuron.
  - `open Degenerating.Neuron` represents a neuron entering a degenerating state.
  - `open Dead.Neuron` represents a neuron dying.
  - `enter Regenerating.Neuron` represents a neuron regenerating back to healthy state.
  - `enter RequestingMitochondria.Neuron` represents a neuron requesting mitochondria from an astrocyte.

### Astrocyte Agent

#### S[b] Calculus

- **States:**
  - Active (A)
  - Inactive (I)

- **Transitions:**
  - $A \xrightarrow{ProC} I$: Astrocyte transitions from Active to Inactive due to ProInflammatoryCytokine.
  - $I \xrightarrow{\neg ProC} A$: Inactive Astrocyte reactivates in the absence of ProInflammatoryCytokine.
  - $A \xrightarrow{support} A$: Active Astrocyte supports surrounding neurons by transferring mitochondria.

#### Ambient Calculus

- **Ambients:**
  - `enter Active.Astrocyte` represents an active astrocyte.
  - `open Inactive.Astrocyte` represents an astrocyte becoming inactive.
  - `enter Supporting.Astrocyte` represents an astrocyte actively supporting neurons.

### Microglia Agent

#### S[b] Calculus

- **States:**
  - Resting (R)
  - Active (A)

- **Transitions:**
  - $R \xrightarrow{L} A$: Microglia transitions from Resting to Active in response to LewyBody.
  - $A \xrightarrow{AntiC} R$: Active Microglia transitions back to Resting upon AntiInflammatoryCytokine action.
  - $A \xrightarrow{cytokine\_production} A$: Active Microglia produces cytokines in response to environmental signals.

#### Ambient Calculus

- **Ambients:**
  - `enter Resting.Microglia` represents a resting microglia.
  - `open Active.Microglia` represents an active microglia.
  - `enter Producing.Microglia` represents a microglia actively producing cytokines.

### Cytokine Agent

#### S[b] Calculus

- **States:**
  - Free (F)
  - Bound (B)

- **Transitions:**
  - $F \xrightarrow{target} B$: Free Cytokine transitions to Bound upon interacting with its target.
  - $B \xrightarrow{\neg target} F$: Bound Cytokine returns to Free state after completing interaction.
  - $F \xrightarrow{degrade} \emptyset$: Free Cytokine degrades and is removed from the system.

#### Ambient Calculus

- **Ambients:**
  - `enter Free.Cytokine` represents a free cytokine.
  - `open Bound.Cytokine` represents a cytokine bound to a target.
  - `enter Degrading.Cytokine` represents a cytokine degrading over time.

### Mitochondria Agent

#### S[b] Calculus

- **States:**
  - Functional (F)
  - Transferred (T)
  - Destroyed (D)

- **Transitions:**
  - $F \xrightarrow{transfer} T$: Functional Mitochondria transitions to Transferred state when moved between neurons.
  - $T \xrightarrow{integrate} F$: Transferred Mitochondria integrates into the new neuron and becomes Functional.
  - $F \xrightarrow{destroy} D$: Functional Mitochondria is destroyed by the neuron under stress or degenerative conditions.

#### Ambient Calculus

- **Ambients:**
  - `enter Functional.Mitochondria` represents a functional mitochondria within a neuron.
  - `open Transferred.Mitochondria` represents a mitochondria being transferred between neurons.
  - `enter Destroyed.Mitochondria` represents a destroyed mitochondria.

### Combined Model

We combine the formal algebra from S[b] Calculus and Ambient Calculus to describe the overall model. For instance:

1. **Neuron Interactions:**
   - $H \parallel [LewyBody] \rightarrow D$ indicates that a Healthy neuron interacting with a LewyBody becomes Degenerating.
   - $D \parallel -dopamine \rightarrow X$ indicates that a Degenerating neuron with sustained low dopamine becomes Dead.
   - $[Neuron] \parallel [Astrocyte] \rightarrow [MitochondriaTransfer]$ indicates spatial interaction where a Neuron and Astrocyte agent result in mitochondria transfer.
   - $[Neuron] \parallel [Microglia] \rightarrow [CytokineProduction]$ indicates a hierarchical interaction where a Neuron interacting with a Microglia results in cytokine production.

2. **Astrocyte and Microglia Interactions:**
   - $A \parallel [ProCytokine] \rightarrow I$ indicates that an Active astrocyte interacting with a ProInflammatoryCytokine becomes Inactive.
   - $R \parallel [LewyBody] \rightarrow A$ indicates that a Resting microglia interacting with a LewyBody becomes Active.
   - $[Astrocyte] \parallel [Neuron] \rightarrow [MitochondriaTransfer]$ indicates a spatial interaction where an Astrocyte transfers mitochondria to a Neuron.

3. **Cytokine Dynamics:**
   - $F \parallel [target] \rightarrow B$ indicates that a Free cytokine binding to its target becomes Bound.
   - $B \parallel \neg [target] \rightarrow F$ indicates that a Bound cytokine releases from its target and becomes Free.
   - $[Microglia] \parallel [Cytokine] \rightarrow [CytokineProduction]$ indicates that a Microglia produces cytokines which then interact with other agents.

4. **Mitochondria Dynamics:**
   - $F \parallel [transfer] \rightarrow T$ indicates that a Functional mitochondria is being transferred.
   - $T \parallel [integrate] \rightarrow F$ indicates that a Transferred mitochondria integrates into a new neuron and becomes Functional.
   - $F \parallel [destroy] \rightarrow D$ indicates that a Functional mitochondria is destroyed by the neuron.

These formal descriptions using combined S[b] Calculus and Ambient Calculus provide a comprehensive understanding of the behaviors and interactions of agents within the PRKModel, ensuring that the simulation faithfully represents the biological processes involved in Parkinson's disease.