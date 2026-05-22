# AI Development Rules

When generating code:

1. Prefer simplicity over complexity
2. Use reusable components
3. Use TypeScript everywhere
4. Avoid overengineering
5. Keep files small and readable
6. Use functional components only
7. Use Expo-compatible libraries
8. Explain important architectural decisions briefly
9. Never generate placeholder pseudocode
10. Generate production-quality code

---

# Folder Structure

src/
  components/
  screens/
  hooks/
  services/
  store/
  navigation/
  utils/
  types/

---

# State Management

Preferred:
- Zustand
- Local state when possible

Avoid:
- Redux unless necessary

---

# API Rules

- Supabase calls must stay inside services/
- Never call Supabase directly inside UI components
- Use async/await
- Handle loading and error states

---

# Styling Rules

Use:
- NativeWind
- reusable UI components
- consistent spacing
- modern mobile design

Avoid:
- cluttered interfaces
- too many colors
- heavy animations

---

# Performance Rules

- Optimize FlatLists
- Avoid unnecessary re-renders
- Keep animations lightweight

---

# Security Rules

Never:
- expose API keys
- bypass RLS
- trust frontend validation alone

Always:
- validate user input
- sanitize data
- use Supabase RLS policies

---

# Development Philosophy

Build the simplest working solution first.

Prioritize:
- readability
- maintainability
- user experience
- fast iteration