## Spring Backend to Supabase Refactor Overview

This refactor replaced the existing Spring Boot backend for GPT chatbot communication with a Supabase Edge Function, simplifying deployment, reducing infrastructure complexity, and improving maintainability by consolidating backend logic alongside Supabase-managed authentication, database, and Row-Level Security (RLS) policies. It retains the same functionality as before, however the way it is implemented is now different.

Previously, the chatbot relied on a standalone Spring Boot service. This setup required managing multiple environments (application servers, CORS rules, API credentials) and introduced friction between backend logic and Supabase features like session persistence. The new architecture removes the separate service entirely. All GPT communication is now handled by a single Supabase Edge Function (supabase/functions/chatbot/index.ts) deployed through Supabase. The snippet bellow shows that it is super easy to call and streamline.

<img width="576" height="223" alt="image" src="https://github.com/user-attachments/assets/7ac5cc14-5457-4795-8e2f-cf3c60604614" />


### 1. Backend migration to Edge Function
Implemented a serverless function that:
- Validates authentication via supabase.auth.getUser().
- Accepts JSON payloads containing chat messages, session IDs, and model settings.
- Returns structured JSON and appropriate HTTP errors (401, 500, etc.).
- Sensitive credentials (OPENAI_API_KEY) are now stored as Supabase secrets.

### 2. Frontend integration
- GPTWrapper now calls the Edge Function.
- All Spring Boot references and environment variables were removed.

### 3. Configuration and cleanup
- Deleted Spring Boot code and relevant environment variables.
- Updated README with local development instructions (supabase edge function).

### Reflection
- The refactor improved maintainability by consolidating infrastructure, simplifying deployment, and leveraging Supabase-native authentication and database features. Future enhancements like analytics and rate limiting, can be implemented with minimal friction. Overall, developers can iterate faster, with fewer moving parts, while preserving the original chat UX.

## WidgetGrid and Widget Components

- This refactor improved maintainability by separating the previously combined WidgetGrid and Widget components into dedicated folders: /widget-grid and /widget-card. Each now contains its own component, styles, and tests, following a clear feature-based structure.
- All imports were updated, and functionality was verified through testing to ensure no regressions in layout recalculations, drag-and-drop, color customization, wallpaper upload, or accessibility features.
- The separation enhances readability, testability, and scalability, allowing developers to modify or extend individual components without impacting others. For instance, animations or new settings can now be added directly in WidgetCard.jsx without touching grid logic.
- This refactor reduced file size, simplified navigation, and made the codebase easier to maintain. Subsequent work benefited from faster testing and isolated updates, demonstrating clear improvements in structure and long-term maintainability.
- During subsequent A2 work, this refactor proved valuable, new widget customization options and grid resizing improvements were implemented quickly without affecting other components. The modular structure reduced merge conflicts, simplified debugging, and allowed parallel development.
