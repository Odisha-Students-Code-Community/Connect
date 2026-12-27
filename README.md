<div align="center">

# 🤝 OSCC Connect — Community Onboarding & Support ❤️

[![OSCC Logo](assets/icons/Full-Logo.png)](https://odisha-students-code-community.github.io/)

**The automated gateway to Odisha Students Code Community (OSCC).**

[![Join OSCC](https://img.shields.io/badge/Request%20Invitation-Join%20OSCC-E52E2E?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Odisha-Students-Code-Community/Connect/issues/new?template=invitation.yml)
[![Official Website](https://img.shields.io/badge/Official%20Website-OSCC%20Portal-101010?style=for-the-badge&logo=google-chrome&logoColor=white)](https://odisha-students-code-community.github.io/)

</div>

---

## ⚡ How It Works

OSCC Connect uses **GitHub IssueOps Automation** to onboard students cleanly and safely:

1. **Submit Invitation Issue:** Open an issue using the [Community Invitation Template](https://github.com/Odisha-Students-Code-Community/Connect/issues/new?template=invitation.yml) and agree to the [Code of Conduct](CODE_OF_CONDUCT.md).
2. **Automated Processing:** Our GitHub Actions workflow checks your account age:
   - Accounts **≥ 7 days old** are invited automatically to `Odisha-Students-Code-Community` and added to the `members` team.
   - Accounts **< 7 days old** are labeled `needs-review` and stay open until a maintainer adds the `approved` label.
3. **Accept Invitation:** Check your notifications or visit [github.com/orgs/Odisha-Students-Code-Community/invitation](https://github.com/orgs/Odisha-Students-Code-Community/invitation) to accept.
4. **Make Membership Public:** Visit the [OSCC People Directory](https://github.com/orgs/Odisha-Students-Code-Community/people), search your username, and change the dropdown from **Private** to **Public** to display the OSCC badge on your GitHub profile.

```mermaid
flowchart LR
    A["Open Invitation Issue"] --> B{"Account ≥ 7 days old?"}
    B -->|Yes| C["Send Org Invite + Add to members"]
    B -->|No| D["Add needs-review label"]
    D --> E["Maintainer adds approved label"]
    E --> C
    C --> F["Add invited label + Close issue"]
```

---

## 🏷️ Automation Labels

| Label | Color | Purpose |
| :--- | :---: | :--- |
| `invite me to the community` | `#0078D7` | Triggers the onboarding workflow on new invitation issues |
| `invited` | `#28A745` | User has been invited (or is already a member) |
| `invite-failed` | `#D73A49` | Onboarding failed and needs maintainer attention |
| `needs-review` | `#FBCA04` | New GitHub account (< 7 days old) awaiting maintainer review |
| `approved` | `#0E8A16` | Maintainer approval to send the invite and close the issue |

---

## 👥 Organization Roles & Progression

Every new member starts in **`members`** with `read` access across public OSCC repositories (member repo creation is disabled).

| Role | Team Slug | Access | How It's Earned |
| :--- | :--- | :---: | :--- |
| **Core Maintainers** | `core-maintainers` | `maintain` | Core org stewards who review PRs and manage automation |
| **Campus Leads** | `campus-leads` | `read` | Student representatives leading OSCC at their college |
| **Patrons** | `patrons` | `read` | Sponsors and supporters backing OSCC initiatives |
| **Contributors** | `contributors` | `read` | Earned automatically by org members on their first merged PR (while staying in `members`) |
| **Members** | `members` | `read` | Default entry role after joining through OSCC Connect |

---

## 🌐 Official Resources

- 🌐 **Official Website:** [odisha-students-code-community.github.io](https://odisha-students-code-community.github.io/)
- 📦 **Website Codebase:** [Odisha-Students-Code-Community.github.io](https://github.com/Odisha-Students-Code-Community/Odisha-Students-Code-Community.github.io)
- 💬 **Community Discussions:** [GitHub Discussions](https://github.com/Odisha-Students-Code-Community/.github/discussions)
- 🏢 **GitHub Organization:** [Odisha-Students-Code-Community](https://github.com/Odisha-Students-Code-Community)
- 📧 **Email:** [oscc.community@gmail.com](mailto:oscc.community@gmail.com)
- 💼 **LinkedIn:** [OSCC Community](https://www.linkedin.com/company/odisha-students-code-community/)

---

## 📄 License

Released under the [MIT License](LICENSE).
Made with ❤️ by **Odisha Students Code Community (OSCC)**.
