# Organization profile and owner setup

The public organization front page is rendered from `profile/README.md`. The
banner, architecture, repository map, badges, and community links are public.

GitHub also shows organization owners a private onboarding panel headed “We
think you're gonna like it here.” Its cards are setup suggestions, not empty
profile sections, and they are not rendered for ordinary public visitors.

## Current setup mapping

| GitHub suggestion | Project state |
|---|---|
| Invite people | Intentionally requires an owner-selected GitHub username; no unknown account is invited automatically. |
| Customize member permissions | Organization access remains an owner decision and should follow least privilege. |
| Create a pull request | Active audit and validation pull requests exist across all five product repositories. |
| Create branch protection | No rule is imposed from the profile repository because it can change release and direct-push workflows; owners should approve a policy first. |
| Auto-assign issues | Requires an explicit maintainer or team. Shared issue forms now route reports to the owning repository without inventing assignees. |
| Run continuous integration | Every product repository has an active GitHub Actions validation workflow; the organization also publishes a reusable Go workflow template. |
| Community | Shared conduct, contribution, governance, security, support, issue, and pull-request files are published from this repository. |

## Public profile settings

The organization settings at **Settings → General → Profile** are configured as
follows. Keep these values synchronized with the public profile and update this
table whenever the organization positioning changes.

| Field | Current value | Rationale |
|---|---|---|
| Display name | Edge Computing LLM | Human-readable form of the organization name. |
| Description | Go-first private multi-model LLM infrastructure and observability for Ubuntu, k3s, NVIDIA GPUs, and constrained edge systems | Matches the repository portfolio and deployed target platform. |
| URL | `https://github.com/Edge-Computing-LLM/.github#readme` | Sends visitors to the maintained organization overview until a dedicated organization website exists. |
| Location | Lahore, Pakistan | Matches the organization owner's published GitHub location. |
| X / Twitter | `https://twitter.com/waqasm86` | Matches the organization owner's published GitHub social handle. |
| Profile picture | `assets/edge-llm-avatar-v2.png` | Original, project-specific, circular-crop-safe mark below GitHub's 1 MB upload limit. |
| Public email | Not published | No project-specific public contact address has been provided. Use repository issues and the security policy's private reporting path instead. |
| Company | Not set | The repositories do not establish a separate company identity. |

The avatar's hexagonal boundary represents an edge compute node. Its connected
nodes represent distributed inference and telemetry, while the teal and green
palette echoes infrastructure health and GPU-accelerated workloads without
copying third-party product marks.

## Settings that require owner identity or policy

Verified domains, a public contact email, public organization members, teams,
assignees, and branch-protection requirements cannot be inferred safely from
source code. Configure them only with real owner information and an agreed
collaboration policy. The current avatar and location were explicitly set from
the project brief and the owner's already-published GitHub profile.

The organization website field points to this profile repository until a
separate project website or verified domain exists.
