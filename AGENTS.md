<!-- BEGIN:react-native-agent-rules -->
# This is NOT the React Native you know

This version uses Expo 54+, React Native 0.81+, and Uniwind. APIs, conventions, and file structure may differ from your training data. Read the documentation for Expo Router and Uniwind before writing code. Heed deprecation notices.
<!-- END:react-native-agent-rules -->

<!-- BEGIN:project-context -->
# Project Context & Business Logic

This is a **Social Network Mobile Application** (Android/iOS) inspired by platforms like Facebook, X, and Instagram. When generating code, designing UI components, or implementing business logic, all AI agents MUST adhere to the following core concepts:

1. **Target Audience & Design System (UI/UX):**
   - The primary target audience is **female**.
   - **Color Palette:** The UI must use a soft, gentle, and feminine color palette. **Light pink** should be the primary theme color. Avoid harsh, dark, or generic enterprise UI themes.
   - **Aesthetics:** Prioritize modern, clean, and elegant mobile-first design.
   - **UI Framework & Ecosystem:** The interface MUST be built using **heroui-native** and **uniwind** for styling. When a new feature or component requires a new dependency, ALWAYS search within the HeroUI Native ecosystem first.

2. **Access Control & Feature Restrictions (Business Logic):**
   - The application implements strict **gender-based access control**.
   - **Female Users:** Have full, unrestricted access to all core features.
   - **Male Users:** Are heavily restricted. They only have basic "read-only" access to view limited information.
   - When building screens, components, or API integrations, always ensure that gender checks are considered and male users are appropriately restricted from core actions.

3. **Architecture & Directory Structure (Clean Architecture):**
   - All AI agents MUST design the code following **Clean Architecture** principles to ensure maintainability and scalability.
   - **Layers Separation:**
     - **Domain Layer:** (Entities, Use Cases) Contains the core business logic and data models. It must be independent of UI and data sources.
     - **Data Layer:** (Repositories, Data Sources, Mappers) Handles data fetching (API, Local DB) and transforms data into Domain models.
     - **Presentation Layer:** (Screens, Components, Hooks) Handles UI rendering and user interaction.
   - **Directory Organization:** Maintain a clean, modular folder structure. Logic should be grouped by feature or layer. Avoid cluttered directories and prioritize clarity in naming.
<!-- END:project-context -->
