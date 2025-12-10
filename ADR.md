## ADR #1: Tech Stack - Docusaurus with ROS 2 Humble and Dual Simulation Environments
- **Context**: Need to establish a stable, accessible platform for a Physical AI & Humanoid Robotics book with integrated documentation, code examples, and hardware integration guides.
- **Decision**: Use Docusaurus for documentation with ROS 2 Humble Hawksbill (LTS until 2027) and dual simulation environments (Gazebo Harmonic + Isaac Sim 2024.2).
- **Alternatives Considered**:
  - Option A: ROS 2 Iron vs Humble - Iron has newer features but shorter LTS
  - Option B: Single simulation environment (either Gazebo or Isaac Sim) vs dual-stack
  - Option C: Different documentation platforms (GitBook, Sphinx, custom solution)
- **Rationale**: Humble provides long-term stability for book longevity; dual simulation environments offer both open-source accessibility (Gazebo) and advanced features (Isaac Sim); Docusaurus provides excellent integration with code examples and easy PDF export.
- **Consequences**: Increased complexity in maintaining two simulation workflows; dependency on LTS support until 2027; consistent documentation experience across web and PDF formats.

## ADR #2: Research Approach - Concurrent Research-While-Writing vs Upfront Research Phase
- **Context**: Need to balance thorough research with efficient writing progress for a technically complex book requiring current sources.
- **Decision**: Implement concurrent research-while-writing approach, conducting research for each chapter during the writing process rather than in a large upfront phase.
- **Alternatives Considered**:
  - Option A: Big upfront research phase covering all chapters before writing begins
  - Option B: Hybrid approach with light upfront research and continued concurrent research
  - Option C: Minimal research with just-in-time fact checking
- **Rationale**: Allows adaptation to new developments during writing; maintains momentum and flow; enables iterative verification of technical claims as they're written; reduces risk of outdated information.
- **Consequences**: Requires constant source verification during writing; potential for discovery of information that necessitates revisiting earlier chapters; ongoing research pipeline must be maintained throughout writing process.

## ADR #3: Code Testing Strategy - Isolated Testing with Clean VM Environment
- **Context**: Need to ensure all code examples in the book are functional and reproducible for readers across different systems.
- **Decision**: Implement isolated testing for every code snippet in a clean Ubuntu 22.04 VM with ROS 2 Humble + Isaac Sim 2024.2, with automated test scripts for each example.
- **Alternatives Considered**:
  - Option A: Testing only on developer machines with varied configurations
  - Option B: Unit testing only critical components vs. testing every code snippet
  - Option C: Cloud-based testing environments vs. local VM approach
- **Rationale**: Clean VM ensures reproducibility for readers; isolated testing catches dependency issues; automated scripts maintain consistency across examples; Ubuntu 22.04 represents common development environment.
- **Consequences**: Significant overhead in testing infrastructure; time investment in creating automated tests; potential for VM-specific issues that don't manifest elsewhere.

## ADR #4: Hardware Scope - On-Premise Primary with Cloud Fallback
- **Context**: Need to define target hardware platform that balances capability, accessibility, and reproducibility for book readers.
- **Decision**: Target on-premise hardware (RTX 4080/4090 + Jetson Orin Nano) as primary platform with cloud fallback options.
- **Alternatives Considered**:
  - Option A: Cloud-first approach using AWS RoboMaker, Google Cloud, Azure robotics services
  - Option B: Budget-conscious approach focusing on lower-end consumer GPUs
  - Option C: Pure simulation without real hardware components
- **Rationale**: On-premise hardware provides full control and reproducibility; RTX 4080/4090 provide necessary compute for VLA models; Jetson Orin Nano offers realistic embedded robotics platform; avoids vendor lock-in and variable cloud costs.
- **Consequences**: Higher initial cost barrier for readers; dependency on specific hardware configurations; potential compatibility issues across different hardware setups.

## ADR #5: VLA Model Depth - Open Reproducible Models vs Proprietary Solutions
- **Context**: Vision-Language-Action models represent a critical component of the book, but there are trade-offs between capability and reproducibility.
- **Decision**: Focus on open, reproducible models (OpenVLA + RT-2-X style implementations) rather than proprietary solutions.
- **Alternatives Considered**:
  - Option A: Proprietary models (e.g., o1-preview) for superior capabilities vs open models
  - Option B: Hybrid approach mixing open and proprietary models
  - Option C: Custom-trained models for specific use cases
- **Rationale**: Ensures readers can reproduce results without proprietary dependencies; aligns with open-source robotics community values; provides transparency in model architectures and training processes; supports educational objectives.
- **Consequences**: Potentially less advanced capabilities compared to state-of-art proprietary models; limited access to cutting-edge features; may require additional effort to achieve comparable performance.

## ADR #6: PDF Pipeline - Docusaurus Native Export vs External Pipeline
- **Context**: Need to generate high-quality PDF versions of the book while maintaining consistency with web documentation.
- **Decision**: Use Docusaurus native PDF export (`@docusaurus/plugin-content-docs`) rather than external pipelines like Pandoc + WeasyPrint.
- **Alternatives Considered**:
  - Option A: Pandoc + WeasyPrint for enhanced formatting control vs Docusaurus native
  - Option B: LaTeX-based pipeline for academic-quality output
  - Option C: Commercial PDF generation tools with advanced features
- **Rationale**: Maintains consistency between web and PDF versions; simplifies workflow and maintenance; leverages existing Docusaurus infrastructure; easier to maintain alongside documentation updates.
- **Consequences**: Less formatting control compared to specialized PDF tools; dependency on Docusaurus PDF plugin capabilities; potential limitations in advanced typography features.

## ADR #7: Timeline Risk Management - Phased Approach with Week 4 Buffer
- **Context**: Managing completion risk for a complex technical book with interdependent components (research, writing, testing, validation).
- **Decision**: Implement 4-week phased timeline with dedicated Week 4 for full review, code testing, PDF export, and deployment rather than compressing all activities.
- **Alternatives Considered**:
  - Option A: Compressed 3-week timeline with parallel activities
  - Option B: Extended 6-week timeline with more research time
  - Option C: Agile sprints with flexible timeline based on completion
- **Rationale**: Provides dedicated time for comprehensive validation; accounts for unexpected technical challenges in robotics/HPC environments; separates creative writing from technical validation phases; ensures quality deliverables.
- **Consequences**: Fixed deadline creates pressure during earlier phases; Week 4 buffer may be insufficient if major issues arise in Weeks 1-3; limited flexibility for extending timeline.

## ADR #8: Source Verification - Strict Academic Standards with Hierarchy
- **Context**: Ensuring technical accuracy and credibility of the book through rigorous source verification while meeting quantity requirements.
- **Decision**: Implement strict source selection rules: minimum 18 total sources with ≥60% peer-reviewed (2019-2025), prioritizing RSS, CoRL, ICRA conferences.
- **Alternatives Considered**:
  - Option A: Lower percentage of peer-reviewed sources with more technical documentation
  - Option B: Broader temporal range (e.g., 2015-2025) vs strict 2019-2025 window
  - Option C: Equal weighting across all source types vs hierarchical approach
- **Rationale**: Maintains academic rigor appropriate for technical subject matter; conference hierarchy ensures high-quality, peer-reviewed content; recent publications ensure current technical relevance; structured verification checklist ensures consistency.
- **Consequences**: May limit inclusion of foundational work published before 2019; potential difficulty finding sufficient recent sources for emerging topics; increased research time to meet quality criteria.