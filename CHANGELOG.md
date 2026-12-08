# Changelog

## 0.2.4

- *Copy* in the context menu of a pull request, and Ctrl+C on a focused one, copies its link. Selected text is still copied as is.

## 0.2.3

- A build whose result expired no longer spins as if it were running. Azure DevOps reports it as queued until someone queues it again; it is now listed under *Failed* with *(expired)*, orange when optional and red when required.

## 0.2.2

- A repository whose watched authors are not teams or groups there, and match none of its pull requests, now says so instead of silently showing nothing. This happens for example with a team name from another organization taken from `prWatcher.authors`; set `authors` on that repository to override them.

## 0.2.1

- A refresh that hangs (for example while saving its results) no longer stops all later refreshes: saving happens in the background, and a refresh still running after 3 minutes is abandoned and started again.
- A dashboard tab that lost its connection to PR Watcher (for example after VS Code restarted its extensions) says so when Refresh gets no answer, instead of silently showing old data.

## 0.2.0

- Five status icons in fixed columns replace the mixed icons next to each pull request: approvals (`1/2`), validation builds, branch policies (lock), comments and auto-complete. Each is red when something required is missing, orange for something less urgent, green when done and faded when there is nothing to show; its tooltip lists the details from the most to the least urgent, so what remains once the problems are solved is green.
- Optional policies and builds are marked *(optional, blocks auto-complete)*, since auto-complete waits for them; those made optional on the pull request (*Make optional*) block nothing and are listed under *Made optional*. The validation icon spins in green while only optional builds run.
- Proof of presence is listed with the branch policies; comment requirements are left out of them, since the comments icon shows the unresolved threads (*Resolved comments: 3/5*).
- No state labels below the titles anymore; hover the icons for the details.
- *Edit Watched Authors…* is in the dashboard's toolbar and sets the authors for all repositories at once; *Add Repository…* only asks for authors when none are set yet.
- *Export Settings…* and *Import Settings…* (links at the top of PR Watcher's settings) share the watched repositories, authors and other settings with your team as a JSON file; importing can add to or replace your own.
- Toolbar order: filter, list or group, add repository, watched authors, last update, refresh, settings.

## 0.1.1

- The dashboard no longer stops updating after a notification about a new pull request was left unanswered, or a request to Azure DevOps did not answer.
- A visible dashboard updates every 2 minutes even when its window is not focused.
- Optional policies that are not met, such as *Link work item*, are listed under the policies not met, marked *(optional)*.
- *Work item linking* is listed as *Link work item*.
- The icons for conflicts, comments and auto-complete line up across rows.

## 0.1.0

- Dashboard tab with the pull requests of watched Azure DevOps repositories: state, approvals on the latest push (`1/2`), *waiting for author* and *rejected* votes, validation builds, blocking branch policies, unresolved comments, merge conflicts and auto-complete.
- States from the most to the least urgent, with short labels only where the icon cannot say it all, such as *Failed <build>*, *Needs re-approval after new push*, *Needs review from <reviewer>* or *Needs proof of presence*.
- Watch the pull requests of teams, groups (including nested groups), people, agents such as `Agency` or build services such as `One Build Service (contoso)` per repository, or everyone's.
- Merged pull requests stay listed for 60 hours (`prWatcher.closedRetentionHours`), collapsed under *Merged* at the end of each repository; abandoned ones too if `prWatcher.showAbandoned` is on.
- Tabs *Active*, *Needs review*, *Mine* and *Recently closed*, and a text filter.
- Status bar count of pull requests that need your review, and notifications for new pull requests.
- Checks for changes every 2 minutes while VS Code is focused, and right away when you come back to it, for example after voting in the browser.
- Sign in with VS Code's Microsoft account, the Azure CLI or a personal access token.
