# Web deployment screenshots

Captured 2026-11-23 on iOS Safari against the live Firebase Hosting deployment at
<https://family-pulse-sznzoj.web.app> — no install, no emulator, no desktop. These
verify the browser build of the app that reviewers are asked to open.

| ![Post-login welcome screen with create and join options](web_mobile_welcome.png) | ![Create-a-family form at phone width](web_mobile_create_family.png) | ![Family created, showing the invite code](web_mobile_family_created.png) |
|:--:|:--:|:--:|
| **Welcome** — post-login state for an account with no family yet: the create/join fork | **Create a family** — the form rendering correctly at phone width | **Family created** — invite code returned and copyable |

| ![Pulse home showing today's schedule and upcoming events](web_mobile_home.png) | ![Navigation drawer listing the app sections](web_mobile_drawer.png) |
|:--:|:--:|
| **Home** — today's schedule, upcoming count, quick navigation | **Navigation** — Calendar, Family, Groups, Free time, Analytics |

The invite code visible in `web_mobile_family_created.png` belongs to a throwaway
test family and is not used for any seeded demo account.
