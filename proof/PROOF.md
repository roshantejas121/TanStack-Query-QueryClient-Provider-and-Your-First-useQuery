# Assignment Proof

This record documents the implementation and verification of the TanStack Query assignment in the public repository [TanStack-Query-QueryClient-Provider-and-Your-First-useQuery][1]. The associated pull request is [PR #1][2].

## Pull-request screenshot

The supplied screenshot is preserved unchanged at [`proof/pull-request-proof.png`](./pull-request-proof.png). It shows the open pull request, the feature branch, the `main` base branch, the changed-file count, the commit count, and the verification summary.

![Pull request proof screenshot](./pull-request-proof.png)

## Tools-used evidence

The following image is a terminal-style record generated from fresh command output. It visibly records the repository visibility check, production build, code-pattern verification, pull-request status, and clean Git branch status.

![Tools and command evidence](./tools-used-evidence.png)

## Implementation evidence

| File | Completed work |
|---|---|
| `client/src/main.jsx` | Imported `QueryClient`, `QueryClientProvider`, and `ReactQueryDevtools`; created one `QueryClient`; wrapped the application with the provider. |
| `client/src/components/ThreadList.jsx` | Replaced manual `useState`/`useEffect` fetching with `useQuery({ queryKey: ["threads"], queryFn: getThreads })`; rendered loading, error, and successful list states. |

## Commands and results

| Command or check | Result |
|---|---|
| `npm run setup` | Completed successfully; root, server, and client dependencies installed. |
| `npm --prefix client run build` | Completed successfully; Vite production build passed. |
| `curl http://127.0.0.1:3001/api/threads` | Returned the five expected thread records from the Express API. |
| `curl http://127.0.0.1:5173/` | Returned the Vite application shell and `/src/main.jsx` entry point. |
| Manual-fetching scan of `ThreadList.jsx` | No prohibited `useState`, `useEffect`, or `queryFn: getThreads()` patterns found. |
| `git diff --check` | Passed with no whitespace errors. |
| Repository visibility check | `isPrivate: false`; the repository is public. |

## Git and pull-request evidence

| Item | Value |
|---|---|
| Feature branch | `feat/implement-tanstack-query` |
| Implementation commit | `d832bdc` — `feat: add TanStack Query thread fetching` |
| Proof update | This document and `proof/pull-request-proof.png` are added to the same feature branch. |
| Base branch | `main` |
| Pull-request status | Open |

## Tools and services used

The work was performed using the repository archive supplied for the assignment, Git for version control, the GitHub command-line interface for repository and pull-request operations, npm for dependency installation and builds, Vite for the client development server, Express for the local API, and `curl` for HTTP verification. The pull-request screenshot was supplied by the user and stored as a proof artifact without being re-opened or modified.

## References

[1]: https://github.com/roshantejas121/TanStack-Query-QueryClient-Provider-and-Your-First-useQuery "Public repository"
[2]: https://github.com/roshantejas121/TanStack-Query-QueryClient-Provider-and-Your-First-useQuery/pull/1 "Pull request #1"
