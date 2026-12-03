---
title: Personal Rclone for Google Drive
---

# Personal Rclone for Google Drive

This personal desktop app uses [Rclone](https://rclone.org/drive/) to mount the owner's Google Drive as a folder on a Linux computer. The owner can browse existing files and folders, open and download files, and upload, edit, rename, move, or delete items through the mount. The app is for the account owner's personal use only.

The app requests full read and write access to Google Drive so the mount can work with existing folders and files and save changes back to Drive. The account owner authorizes access through Google. Rclone then connects directly from the Linux computer to Google's APIs. It keeps OAuth tokens and a file cache on that computer.

See the [Privacy Policy](./privacy.html) for details about Drive access, local storage, and how to revoke access.
