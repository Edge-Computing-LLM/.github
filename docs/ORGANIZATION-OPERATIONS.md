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

## Settings that require owner identity or policy

An avatar, verified domain, public contact email, geographic location, public
organization members, teams, assignees, and branch-protection requirements
cannot be inferred safely from source code. Configure them only with real owner
information and an agreed collaboration policy.

The organization website field points to this profile repository until a
separate project website or verified domain exists.
