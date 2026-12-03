---
title: Privacy Policy | Personal Rclone for Google Drive
---

# Privacy Policy

This policy covers [Personal Rclone for Google Drive](./), a Linux desktop OAuth app used by the account owner to mount and manage their own Google Drive with Rclone.

## Google Drive access and use

The app requests the full Google Drive read/write scope (`https://www.googleapis.com/auth/drive`). Google classifies this as a restricted scope. It allows Rclone to work with existing files and folders across the authorized Drive, subject to the account's permissions. Rclone reads file contents and metadata such as file names, IDs, sizes, and modification times to display the folder structure and open or download files. It uses write access to upload files, save edits, rename or move items, and carry out deletions initiated through the mount. [Google Drive API scopes](https://developers.google.com/workspace/drive/api/guides/api-specific-auth)

The account owner signs in through Google. Rclone sends authorization and token requests directly to Google and exchanges file contents and metadata directly with the Google Drive API over HTTPS. Drive data is used solely to operate the mount and carry out the owner's file operations. The app runs on the owner's computer and has no separate backend that receives Drive data or OAuth tokens.

## Local storage and retention

Rclone stores OAuth access and refresh tokens in its local configuration. The access token authorizes API requests. The refresh token lets Rclone obtain a new access token while the grant is valid. These tokens can remain in the configuration until the owner removes the Google Drive connection from Rclone or deletes the corresponding configuration data.

Rclone's local mount cache can hold file contents read from Drive and changes waiting to be uploaded. Cached data stays on the computer until Rclone evicts it under the configured cache settings or the owner clears it. [Rclone mount cache documentation](https://rclone.org/commands/rclone_mount/#vfs-file-caching)

## Revoking access and deleting local data

You can revoke access at any time in your [Google Account's third-party connections](https://myaccount.google.com/connections). Select the app, choose **Remove access**, and confirm. To remove local data, close open files, make sure any changes you want to keep have finished uploading, and stop the mount. Then remove the Google Drive connection from Rclone's configuration and clear its local mount cache. Revocation stops future authorized access. Cached copies, files you saved separately, and files already in Google Drive must be managed separately.

## Google API Limited Use

The app's use of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including its Limited Use requirements, and the applicable [Google Workspace user data and developer policy](https://developers.google.com/workspace/workspace-api-user-data-developer-policy).

## Website hosting

GitHub Pages hosts this informational website. GitHub may log visitors' IP addresses for security. The website has no role in Google sign-in or in transferring Drive data. [GitHub Pages documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages)
