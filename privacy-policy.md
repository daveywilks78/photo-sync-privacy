# Privacy Policy for Photo Sync Application

**Last Updated:** December 9, 2025

## Introduction

This privacy policy describes how the Photo Sync application ("we", "our", or "the application") handles user data when syncing photos between a local computer folder and Google Photos.

## Data Collection and Use

### What Data We Access

- **Google Photos Library**: The application accesses your Google Photos library to:
  - Upload photos from your local computer to Google Photos albums
  - Read existing photos in albums
  - Remove photos from albums that have been deleted locally

### How We Use Your Data

- **Photo Synchronization**: Photos are uploaded, read, and managed in your Google Photos account to keep your local folder and Google Photos album in sync.
- **No Data Storage**: This application does not store, copy, or retain any of your photos or personal data. All operations are performed directly between your local computer and Google Photos.
- **No Data Sharing**: We do not share, sell, or transmit your photos or data to any third parties.

## Authentication

The application uses OAuth 2.0 authentication provided by Google to access your Google Photos account. This authentication:
- Is handled securely through Google's authentication system
- Requires your explicit consent
- Stores only authentication tokens locally on your computer (in `token.pickle`)
- Does not store your Google account password

## Data Security

- Authentication tokens are stored locally on your computer only
- No data is transmitted to external servers except to Google Photos API
- All communication with Google Photos uses secure HTTPS connections

## Your Rights

You have the right to:
- Revoke access to your Google Photos account at any time through your Google Account settings
- Delete the application's authentication token by deleting the `token.pickle` file
- Stop using the application at any time

## Changes to This Privacy Policy

We may update this privacy policy from time to time. The "Last Updated" date at the top indicates when changes were made.

## Contact

If you have questions about this privacy policy or how the application handles your data, please contact the application administrator through your Google Cloud Console project settings.

## Compliance

This application complies with:
- Google API Services User Data Policy
- Google OAuth 2.0 Policies
- General data protection best practices

---

**Note**: This is a personal automation tool. All data processing occurs locally on your computer and directly with Google Photos. No intermediate servers or third-party services are involved.

