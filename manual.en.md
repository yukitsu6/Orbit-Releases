# Orbit user guide

## Getting started

Orbit is an unofficial Windows browser for organizing ChatGPT and Codex web sessions across tabs and windows. Orbit is independent of OpenAI and is not endorsed or sponsored by OpenAI. Service terms, fees and usage limits apply separately.

You need Windows 11 x64, .NET 10 Desktop Runtime x64, Microsoft Edge WebView2 Evergreen Runtime and an internet connection. Extract the ZIP, read LICENSE.txt and run Orbit.exe. Orbit needs no installer.

Start a chat

1. Sign in on the official ChatGPT page. Orbit uses a separate session from Chrome.
2. Choose New chat at the top right. To open Codex, use the arrow next to New chat.
3. To continue a conversation, use the site's history or press Ctrl+L to enter a supported official chat URL. Orbit removes query parameters and fragments.

Try opening two tabs, pressing F2 to name them Research and Implementation, then pressing Ctrl+Shift+S to view them side by side.

Choose Settings → User guide to open this window. Return to Workspace to use your chats while reading. Press Esc in the guide to close it.

## When a tab still says ChatGPT 01

1. In Settings → Display size, enable “Use page titles unless a custom name is set”.
2. Select the tab, press F2, clear the display name and save.
3. Open an existing conversation and wait for the page to load. Orbit shows a number such as ChatGPT 01 on new pages and when it cannot obtain a specific title.

For a reliable label, enter a short name with F2. The tab, sidebar and window title update together. This does not rename the conversation on the website.

Press Ctrl+K to find chats by name, project or manual status.

## Projects and colors

New profiles start with Uncategorized. Projects organize tabs locally on this PC.

Add a project with the + next to Projects. Choose a name and color and save. In narrow windows, use Ctrl+B to open the project list.

Move a tab by pressing F2 and choosing a project, or right-click the tab and choose Move to project.

Right-click a project and choose Edit name and color. The project color identifies its tabs and title bars.

To remove a project, right-click it and confirm Delete project. Chats and history move to Uncategorized. You cannot delete Uncategorized.

## Tabs, split view and windows

Drag tabs to reorder them. Use the arrows on the tab strip or Ctrl+K to find a hidden tab.

Press Ctrl+Shift+S to split the view. Orbit adds a new tab if you have only one. If several tabs are available, choose a second one. Drag the divider to resize. Select the side you want to keep and press the shortcut again.

Press Ctrl+Shift+D to detach the selected tab. Use it in the detached window to return the tab to the main window.

The × on a detached window returns all its tabs to the main window. Ctrl+W closes a tab. The × on the main window exits all windows after confirmation. Check drafts and uploads first.

## Screenshots and attachments

1. Check the destination tab and conversation. Pin important work.
2. Press Win+Shift+S and capture just the area you want, or copy an image from an image editor.
3. Click the chat input and press Ctrl+V. You can also drag an image file into the input or use the site's attachment button.
4. Repeat for more images. Check the preview count and remove any private information before using the site's Send button.

If pasting fails, click the input again or try choosing a PNG file. If sending fails, check your sign-in, usage limits and the site's error message. A preview does not confirm delivery. Check the conversation before retrying.

## Protect tasks and approvals

Click Unknown or the current status above a chat. Marking a tab Running, Approval, Sending or Draft / files protects it. The pending approval count reflects manual labels. Review and approve requests on the site yourself.

Use the pin or Ctrl+Shift+P for independent protection. Removing the pin leaves status-based protection in effect. Change the status to Done only after the work finishes.

Protection limits Orbit's memory management. It cannot prevent network outages, PC sleep or site timeouts. Check the actual task page as well as notifications.

## Resources, memory and sleep

Resources shows private RAM in use by related processes and committed memory. Shared processes account for differences between tab totals and application totals. A dash means Orbit cannot assign separate usage to that tab.

Changes in Settings → Memory take effect after restarting Orbit.

Standard lets WebView2 manage memory.
Reduce memory after 40s is the default. Orbit requests less memory when an unprotected tab has been hidden for about 40 seconds.
Reduce memory immediately makes the same request as soon as a tab is hidden. Neither mode suspends tabs automatically. Showing a tab restores its normal target.

Manual suspension requires a restart after selection. Mark finished work Done, unpin it, open Resources and choose Sleep for the hidden tab. Confirm only if nothing is pending. Select the tab or choose Resume to return. Work and notifications may stop during suspension. Avoid it for pending approvals, drafts and attachments.

## Saved URLs, history and recovery

Close page and keep URL closes the actual page. In Resources, use the … menu on a completed hidden chat with a recognized URL, no protection and no unread notification. Drafts and notifications will be lost. Choose Open saved URL to load a fresh copy from the site.

History lists the last 40 tabs closed in Orbit. Select one to open it in a new tab. Ctrl+Shift+T reopens the most recent entry.

On restart, Orbit restores supported URLs, names, projects, tab order, window positions and split views. It cannot recover unsent text, attachments, site activity or approval state.

## Language, colors and text size

Press Ctrl+, for Settings. Select English or 日本語 under Language to update Orbit windows. Change the website language within the service itself.

Under Browser color, select a preset or Custom. Choose Reset color to restore the default. Project colors remain independent.

App text adjusts menus and tabs from 85% to 135%. Chat text changes whole-page zoom from 75% to 150%, including buttons and inputs. Each Reset button returns its setting to 100%.

## Sign-in and startup problems

Google sign-in cannot run inside this embedded browser. Use your original sign-in method. Email, Microsoft or Apple may be options only if offered by the site and already available for your account. Compatibility varies. For Google-only accounts, use a regular browser. Its session does not transfer to Orbit.

Site updates may affect sign-in, uploads, notifications and page titles. Background activity and memory savings depend on your system and workload. Neither is guaranteed.

Restore paused. After an unexpected exit, use Open this tab to try one page at a time. If a page prevents startup, exit Orbit and run .\Orbit.exe --safe from PowerShell in the application folder.

Orbit will not start. Check the .NET 10 Desktop Runtime x64, WebView2 Evergreen, free disk space and write permissions.

See README.md for official Microsoft download links. A missing .NET runtime may trigger a system prompt before Orbit can open.

Data and removal. New profiles use %LOCALAPPDATA%\Orbit. Upgraded profiles may use %LOCALAPPDATA%\AstraDesk. Orbit encrypts workspace.dat and its backup for your Windows user. WebView2 manages cookies and caches. Other software using the same Windows account may still access data.

Close all windows and remove the extracted program files. This keeps your settings. To erase local data as well, sign out first, check whether an older version shares the folder, then remove only the relevant data folder yourself. This is irreversible and does not delete online chat history.

License. Use of Orbit is free of charge. Modification and redistribution are not permitted. See LICENSE.txt for terms and THIRD-PARTY.md and licenses for separate third-party terms.

## Keyboard shortcuts

Ctrl+T    New chat
Ctrl+Shift+N    Codex
Ctrl+L    Open chat URL
Ctrl+K    Find a chat
Ctrl+B    Project list
F2    Edit name and project
Ctrl+Tab / Ctrl+Shift+Tab    Next / previous tab
Ctrl+Shift+D    Detach / return to main window
Ctrl+Shift+S    Toggle split view
Ctrl+Shift+P    Toggle pin
Ctrl+W    Close tab
Ctrl+Shift+T    Reopen last closed tab
Ctrl+R / F5    Reload after confirmation
Ctrl+Plus / Ctrl+Minus / Ctrl+0    Zoom in / out / reset
Ctrl+,    Settings
F6    Focus controls, then use arrows or Tab and Enter
Ctrl+F    Focus search in the guide
Esc    Close the guide
