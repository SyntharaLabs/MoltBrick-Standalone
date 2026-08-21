# Vercel Production Source Backup

- Production URL: `https://moltbrick.vercel.app`
- Immutable Production deployment: `dpl_7uYiPb3UVNXmLP42oAB63ztRp5yr`
- GitHub repository: `SyntharaLabs/MoltBrick-Standalone` (private)
- Recovery date: `2026-08-21`

This repository backs up the standalone MoltBrick URL. The embedded MoltLab copy at /moltbrick/ is a different artifact and remains backed up in the private MoltLab repository.

The runtime entry file was recovered from the immutable Vercel deployment and verified byte-for-byte against the public Production URL before this backup was committed. Provider output, dependencies, caches, environment files, keypairs, credentials, and authority-wallet material are excluded.

## Release policy

After every approved Vercel Production update, immediately synchronize the exact deployed source to this private GitHub repository, fresh-clone it, verify Production parity, and confirm that the Vercel deployment remained unchanged during backup.
