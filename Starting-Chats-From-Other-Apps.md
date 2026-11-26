# Starting Chats From Other Apps

> Arrives with the next release, on the experimental channel first. Windows only for now.

Another app on your computer — a task board, a script, your own tool — can ask PiCode to
**open a project, start a pi chat with an assignment, and hand back the session id**, so the app
knows which conversation belongs to which of its tasks.

## 🔌 Turning it on

**Settings › Chat and agent › Let other apps start chats.** It is off until you turn it on, and
it belongs to each computer: Cloud Sync never turns it on somewhere else. Turn it off again and
nothing is listening any more.

## 🔒 Who can connect

Only apps running **as your Windows account, on this computer**:

- Windows refuses any client coming over the network (`PIPE_REJECT_REMOTE_CLIENTS`). Checked
  against `\\localhost\pipe\…` and `\\<computer>\pipe\…`, the paths another computer would use.
- The connection's permissions name only your account and deny network access.
- Each start of PiCode creates a fresh token, which every request must carry, as an extra lock.

## ▶️ Trying it from PowerShell

```powershell
.\docs\examples\start-pi-session.ps1 -UserData "$env:APPDATA\PiCode" -Folder D:\projects\shop -TaskId OMPM-42 -Prompt "Fix the login"
```

For the portable build, `-UserData` is `<portable folder>\data\user-data`. If PiCode is closed, the
script starts it in that folder and waits for it.

What you see in PiCode:

- the window that already has that project comes to the front, or a new window opens; it never
  replaces the project you have open in another window;
- if the folder is not trusted yet, PiCode asks first, and nothing is sent until you agree;
- a new chat starts with the assignment, and appears in **Sessions** as `OMPM-42 · Fix the login`;
- it uses the same memory as any other chat in that project.

## 🧾 One task, one start

PiCode remembers every task id it was given, so retrying is always safe:

| You send again… | PiCode answers |
| --- | --- |
| the same task, already started | the same session, nothing sent again |
| the same task, still starting | the result of the first request |
| the same task id with another folder or assignment | `task_conflict` |
| a task PiCode cannot confirm (it closed halfway) | `outcome_uncertain`, nothing sent again |

To send an uncertain task anyway, the app has to ask for it on purpose (`resendUncertain`).

An assignment cannot start with `/` or `@`: the chat would read it as a command or as another
participant, and it would never reach pi as the assignment.

The full protocol, error codes and design live in
[`docs/ENTRADA-LOCAL.md`](https://github.com/Tomas-Platero/PiCode/blob/experimental/docs/ENTRADA-LOCAL.md)
(Spanish) and ADR-047.

## ⏭️ Not yet

- Watching the reply live, sending another message, or stopping a turn from the other app.
- Apps that run as a Windows service (*Local System*): they are not your account, so they cannot
  connect.
