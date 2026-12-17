---
type: how-to
title: "Install Aembit Desktop and sign in"
description: "Install Aembit Desktop on Windows 11, sign in through your Identity Provider, and route a tool to it."
resource: https://docs.aembit.io/user-guide/desktop/install/
interface: cli
tags: ["desktop"]
timestamp: 2026-12-17T14:04:41-08:00
---

# Install Aembit Desktop and sign in

> **Aembit Desktop public beta**
>
> Aembit Desktop is in public beta. Commands and configuration might change before general availability.

Install Aembit Desktop on your Windows 11 machine, trust your Aembit Tenant’s certificate authority, sign in through your Identity Provider, and point a tool at the local proxy. Everything here happens on your own machine. An Aembit Tenant administrator does the other half in the Aembit Tenant UI, following [Set up user access for Aembit Desktop](set-up-user-access.md).

## Before you begin

Get these from your Aembit Tenant administrator before you start:

* **The Aembit Client ID.** Everyone who signs in through the same Identity Provider uses the same value, and you pass it to `adt login`. It identifies your Identity Provider for Aembit Desktop sign-in; a Client Workload‘s Aembit Client ID is a different value.

* **Your tenant ID.** It’s the first part of your Aembit Tenant UI address: the tenant ID in `https://abc123.aembit.io` is `abc123`.

* **The address of a service you can reach**, which the administrator configured as a Server Workload.

You also need a Windows 11 machine and permission to install software on it. The installer writes to `C:\Program Files\` and changes the system `PATH`, so it prompts for administrator approval.

> **Windows Subsystem for Linux is not supported**
>
> Aembit does not support running tools inside Windows Subsystem for Linux (WSL) with Aembit Desktop. Run each tool that uses Aembit Desktop directly on Windows.

## Install Aembit Desktop

1. Download the Windows installer from the [Aembit Desktop releases page](https://docs.aembit.io/releases/desktop/).

   The filename is `aembit_desktop_windows_amd64_<version>.msi`. The releases page lists the checksum beside the download and shows how to verify it.

2. Run the installer and accept the administrator prompt.

   The installer puts `adt.exe` in `C:\Program Files\Aembit\Desktop\` for every account on the machine and adds that directory to the system `PATH`. When an earlier version is already installed, follow [Upgrade Aembit Desktop](#upgrade-aembit-desktop) instead.

3. Open a new terminal and confirm that `adt` is on your `PATH`:

   ```powershell
   adt --version
   ```

   The terminal must be one you opened after the install finished, because an existing terminal holds the `PATH` it started with.

## Trust the Aembit Tenant CA certificate

Aembit Desktop terminates TLS on its way through the local proxy, using a certificate issued under your Aembit Tenant’s certificate authority. When the Client Workload has a [standalone certificate authority](../deploy-install/advanced-options/tls-decrypt/configure-tls-decrypt-standalone-ca.md), Aembit Cloud issues the certificate under that one instead. Your machine rejects those connections until it trusts that certificate authority.

1. Write the certificate to a file, substituting your own tenant ID:

   ```powershell
   adt get-tenant-ca-cert --tenant-id abc123 --file aembit-tenant-ca.crt
   ```

   `adt` saves the certificate and installs nothing. It also prints a `certutil` command that trusts the certificate for your Windows user only, which the next step replaces with a machine-wide import.

2. Add the certificate to the machine’s trusted root store from an elevated PowerShell prompt:

   ```powershell
   Import-Certificate -FilePath .\aembit-tenant-ca.crt -CertStoreLocation Cert:\LocalMachine\Root
   ```

   Tools that keep their own trust store, such as some language runtimes and container images, need the certificate added there as well.

3. Close the elevated prompt, and run the rest of the `adt` commands from a regular PowerShell window. Background services started from an elevated prompt run with administrator privileges.

## Start Aembit Desktop

```powershell
adt start
```

`adt start` launches two background services: one that holds your session credentials and one that runs the proxy on `127.0.0.1`, port 8000 unless your administrator changed it. It prints the address the proxy listens on. Both keep running after you close the terminal.

Start Aembit Desktop before you set `HTTP_PROXY` or `HTTPS_PROXY` for your tools. The proxy service refuses to start when either variable already points at its own address, because that would send its own outbound traffic back to itself. It also refuses when a variable is unset and your system proxy settings point at that address.

### Start Aembit Desktop when you log in

To run `adt start` each time you log in to your Windows user account, run:

```shell
adt config autostart enable
```

It prints `Auto-start: enabled`, and `adt status` shows the same line from then on. A console window opens each time Aembit Desktop starts this way. Starting this way does not sign you in, so run `adt login` when your session ends. To turn it off, run `adt config autostart disable`.

## Sign in

1. Run `adt login` with the Aembit Client ID your administrator gave you:

   ```powershell
   adt login --client-id <aembit-client-id>
   ```

   When your administrator delivered the Aembit Client ID in a settings file, run `adt login` without `--client-id`. `adt` prints the authorization URL and opens it in your default browser. Pass `--no-browser` to have it print the URL without opening anything, then open the URL yourself.

2. Sign in at your Identity Provider in the browser, under whatever rules your organization already enforces.

   `adt` prints `Login successful.` once it stores the session.

Your session lasts as long as your administrator configured. The credential service renews your tokens on a schedule while it runs. The session ends early when the credential service goes a full Token Lifetime without renewing, for example because your machine was off or you ran `adt stop`. It ends at the Absolute Token Lifetime however often it renewed. Either way, you run `adt login` again.

The credential service also stops renewing after a renewal fails, for example because your machine had no network connection at that moment. Run `adt stop` and then `adt start` to retry the renewal, or run `adt login` if that doesn’t restore access.

## Route a tool through the proxy

A tool’s traffic goes through Aembit Desktop only when the tool uses the local proxy. After `adt start` has run, point your tools at the local proxy with `adt beta shell` or `adt beta env`. Both set the proxy environment variables, such as `HTTP_PROXY` and `HTTPS_PROXY`, to the running proxy’s address and port. They replace any values already set.

To open a new shell that uses the proxy:

```powershell
adt beta shell
```

To use the proxy in the current PowerShell session:

```powershell
adt beta env --pwsh | Invoke-Expression
```

On its own, `adt beta env` prints the commands without running them. Here `HTTPS_PROXY` already points at another proxy, and the output points at the running proxy instead:

```powershell
$env:HTTPS_PROXY = "http://proxy.example.com:9000"
adt beta env --pwsh
```

**Output**

```text
$env:HTTP_PROXY = 'http://127.0.0.1:8000';
$env:HTTPS_PROXY = 'http://127.0.0.1:8000';
```

The output shows port 8000 because the proxy is running on that port.

Both commands read the port once, so run them again if the port changes. Neither sets `NO_PROXY`, so set it for any host that must bypass the proxy. For a tool with its own proxy setting, use `http://127.0.0.1:8000`, or the port `adt start` printed if your administrator changed it. For details on both commands, see [`adt beta shell` and `adt beta env`](reference.md#adt-beta-shell-and-adt-beta-env).

Don’t run `adt start` from a shell that already points at the local proxy, such as one `adt beta shell` opened. The proxy service refuses to start there, because its own outbound traffic would come back to itself.

## Verify access

Replace `8000` with the port `adt start` printed if your administrator changed it.

```powershell
curl.exe --proxy "http://127.0.0.1:8000" "https://<server-workload-address>"
```

Type `curl.exe`, with the extension. In Windows PowerShell, `curl` is an alias for `Invoke-WebRequest`, which takes different options and ignores the `--proxy` flag.

Test against a service that rejects requests without a valid credential. A successful response from such a service means the request reached it with an Aembit-brokered credential attached, because you never supplied one. A service that accepts requests without a credential can respond even when no Client Workload matches you, because the proxy then passes the HTTPS connection through without injecting anything. A rejection can instead come from the service, the target URL, the network, or TLS certificate validation. Ask your administrator to use Access Authorization Events to determine whether Aembit denied the request. They can then confirm that an active Access Policy and its components match the request.

Run `adt status` at any time to see whether the services are running and whether you hold a current session. Add `--verbose` for process IDs and credential storage detail.

## Stop and sign out

```powershell
adt logout
```

`adt logout` discards the stored session, and the next `adt login` sends you back to your Identity Provider. Run it before `adt stop`, because it reaches the credential service to clear what that service holds.

```powershell
adt stop
```

`adt stop` stops both background services. It leaves your session in place, so `adt start` after a plain `adt stop` picks up where you left off.

## Upgrade Aembit Desktop

1. Download the newer installer from the [Aembit Desktop releases page](https://docs.aembit.io/releases/desktop/) and run it.

   The installer runs `adt stop` for your account before it replaces `adt.exe`. It leaves your session, settings, and logs in place.

2. Run `adt start`.

When another account on the machine still runs Aembit Desktop, the installer reports that it is still running in the background. Run `adt stop` in that account, or restart the machine, and then run the installer again.

The installer does not replace a newer version with an older one. It reports `A newer version of Aembit Desktop is already installed.` To go back to an older version, uninstall Aembit Desktop first and then install the older version.

## Uninstall Aembit Desktop

1. If you ran `adt config autostart enable`, run `adt config autostart disable`.

   The uninstaller leaves that setting in place.

2. To remove your settings, logs, stored session, and its encryption key as well, run `adt pristine` first.

   The uninstaller leaves them in place, and `adt pristine` needs `adt.exe`, which the uninstaller removes.

3. In Windows **Settings**, go to **Apps** > **Installed apps**, and uninstall **Aembit Desktop**.

   The uninstaller runs `adt stop` for your account, removes `adt.exe`, and removes `C:\Program Files\Aembit\Desktop\` from the system `PATH`. It leaves the system settings files that your administrator placed.

## Troubleshooting

When a command fails or a tool can’t reach a service, see [Troubleshoot Aembit Desktop](troubleshooting.md).

## Next steps

* [Aembit Desktop reference](reference.md) - Every `adt` command and option, the settings, the environment variables, and the defaults and limits
* [Aembit Desktop concepts](concepts.md) - What the two background services do and how a credential reaches a request
* [What Aembit Desktop supports](reference.md#supported-platforms-and-protocols) - The platforms, protocols, and sign-in methods Aembit Desktop supports
