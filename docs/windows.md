# Windows

Razor has no Windows build. On Windows it runs inside WSL 2, Windows' built-in Linux, as the Linux release: the server, its agents and their conversations all live in Linux, and the agents can still run Windows programs. This page was written from an install on Windows 11 with WSL 2.6 and Ubuntu 24.04.

## 1. Install Ubuntu in WSL 2

Install Ubuntu 24.04 from PowerShell run as administrator:

```powershell
wsl --install -d Ubuntu-24.04
```

If this is the first time WSL is installed, Windows may ask you to restart; do, then go on.

1. Open Ubuntu from the Start menu and choose a Linux user name and password when asked. Everything until section 3 runs in Ubuntu's shell.
2. Check that systemd is on, which Razor's background service needs: `cat /etc/wsl.conf` should show `systemd=true` under `[boot]`. Ubuntu's image has it; if yours does not, add those two lines with `sudo nano /etc/wsl.conf` and run `wsl --shutdown` in PowerShell.
3. Install what the release needs, and turn on lingering, so that your background service starts when Ubuntu starts rather than only while a shell is open:

```sh
sudo apt-get update && sudo apt-get install curl ca-certificates git
sudo loginctl enable-linger "$USER"
```

## 2. Install Razor and check it runs

In Ubuntu's shell, run the install command from the [README](../README.md). It starts setup, which asks a few questions and signs you in to your model provider; the [Quickstart](quickstart.md) explains each one. Say yes to running Razor in the background: with lingering on, setup reports that the service starts at boot.

Then `razor doctor` should say `Server: running` and `Service: installed`. To use Razor, open Ubuntu and run `razor`, as on any Linux machine.

Keep Razor's own folder, `~/.razor`, and the repositories agents work in inside your Linux home folder. Linux programs reach the Windows drive, under `/mnt/c`, much more slowly. The one exception is a clone for Windows builds, [below](#running-windows-programs-from-agents).

## 3. Keep Razor running

WSL stops Ubuntu soon after the last Windows program using it exits, background service or not, and nothing starts it again when Windows starts. Three settings keep Razor reachable.

**When no window is open.** Create `.wslconfig` in your Windows user folder (`C:\Users\<you>\.wslconfig`):

```ini
[general]
instanceIdleTimeout=-1

[wsl2]
vmIdleTimeout=-1
```

The first line stops WSL shutting Ubuntu down when it is idle, the second stops it shutting down the virtual machine Ubuntu runs in. The first needs WSL 2.5.4 or later: `wsl --version` shows yours and `wsl --update` updates it. Then run `wsl --shutdown` in PowerShell so the next start reads the file. It stops everything running in WSL, Razor too; the next step starts it again.

**After a restart.** Register a task that starts Ubuntu when Windows starts and when you sign in, so Razor comes back before anyone signs in. In PowerShell run as administrator, signed in as the account that owns Ubuntu:

```powershell
$action = New-ScheduledTaskAction -Execute "C:\Windows\System32\wsl.exe" -Argument "-d Ubuntu-24.04 --exec /bin/true"
$triggers = (New-ScheduledTaskTrigger -AtStartup), (New-ScheduledTaskTrigger -AtLogOn -User "$env:COMPUTERNAME\$env:USERNAME")
$principal = New-ScheduledTaskPrincipal -UserId "$env:COMPUTERNAME\$env:USERNAME" -LogonType S4U
$settings = New-ScheduledTaskSettingsSet -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries -StartWhenAvailable
Register-ScheduledTask -TaskName "Razor WSL server" -Action $action -Trigger $triggers -Principal $principal -Settings $settings
Start-ScheduledTask -TaskName "Razor WSL server"
```

`S4U` runs the task as you without storing your password. The task only starts Ubuntu; systemd then starts Razor's service. `Unregister-ScheduledTask -TaskName "Razor WSL server"` removes it.

**While Windows sleeps.** Razor cannot answer then. To keep a plugged-in PC reachable, set it never to sleep when plugged in, in Settings, under System, then Power.

## 4. Reach it from your other machines

Pairing is optional: it lets the Razor on your other machines list this one's agents and start helpers here, and the reverse ([More machines](machines.md)). On another machine with Razor, run `razor devices add windows`; in Ubuntu's shell, run `razor devices join <that machine's name>` and paste the code it showed. It works with WSL's default network settings and no port forwarding.

## Running Windows programs from agents

An agent's commands run in Linux, and Windows programs on your Windows `PATH` run from there by name with `.exe`, such as `cmd.exe /c ver` or `powershell.exe`. This works from the background service too.

- A Windows program started in a Linux folder sees it as a network path, `\\wsl.localhost\Ubuntu-24.04\home\<you>\…`. `cmd.exe` refuses that as its working folder and starts in `C:\Windows` instead; Windows build tools may be slow on it or refuse it.
- For Windows builds, keep a clone on the Windows drive, such as `/mnt/c/Users/<you>/code/app`, and ask the agent to run the build there.
- A helper, an agent your agent starts for one task, works in its own copy of the repository, which is always in Linux, under `~/.razor/chats`.
- Razor's Linux desktop control does not reach native Windows apps. For supported Linux apps under WSLg, set WSLg's `DISPLAY` with an `Environment=` line in a systemd user service override for Razor, then restart the service. Setting it only in the shell running `razor doctor` does not help.
