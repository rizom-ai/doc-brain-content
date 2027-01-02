---
title: "Sign-in and access recovery"
section: "Get help"
order: 20
slug: "access"
description: "Recover a lost passkey, replace a device, review permissions or suspend a departing member"
---

# Sign-in and access recovery

Start at **your Brain's address**, not this handbook. A passkey for one Brain doesn't sign you into another. If you were invited but never set up a passkey, ask the sender to check the invitation before trying account recovery.

## <a name="lost-passkey"></a>Lost passkey or device? Start here

1. At the original sign-in address select **Choose passkey**. Try another device or password manager where your passkey is available. If you still have a working session, keep it open.
2. If you can sign in, choose your initial, then **You**. Under **Signing in**, add a replacement passkey and test it in a separate browser session before removing your last working sign-in method.
3. If you can't sign in, contact a known administrator directly. Give them your Brain's address and the account you used, not a passkey or setup link. Ask them to restore access to the **existing** account.
4. If the device was lost or stolen, have an admin revoke affected access promptly. Review active sessions, linked identities and the app passwords under **You → As a drive on your computer**. A new passkey does not revoke a Drive password.

Once back in, open a familiar entry and check your role on **You**. Seeing only what is public and shared with you usually means you have Public access, not that your files disappeared.

## <a name="help-a-member"></a>Help a member regain access

**Admin:** verify the person's identity through an existing trusted channel. On the **People** page in Studio, open the person, check their role and whether they can come in, and look at **Ways to sign in**. Don't use a fresh invitation to work around a suspended account.

- For a compromised device, use **Remove this passkey** for the affected one and **Sign them out everywhere** where appropriate. Make sure the person knows they'll need to sign in again.
- For an active account, use **Make a sign-in link** when offered. A verified channel may be required. Deliver the single-use link privately to the verified person. Never paste it into a team chat or support ticket.
- Ask the member to sign in again and check access. Review the **What happened** page. If recovery isn't offered, involve the operator rather than granting a second account elevated access.

## <a name="leaving"></a>Someone is leaving the team

**Admin:** agree on the handover and the time access ends. Make sure another admin can sign in. Transfer responsibility for shared work, scheduled posts and integrations without exchanging personal credentials.

1. On the **People** page, open the person, verify who it is and choose **Suspend**. Read the confirmation. If it is not there, read what the page says about them and involve another administrator. Do not delete the account just to stop access.
2. Check that the page says they are suspended, and review **What happened**. Cancel any outstanding invitations for the person. A suspended person's Drive app passwords end for good, so they create new ones if you reactivate them; downloaded files don't disappear.
3. Review linked chat accounts, repository membership, shared channels, external services and any credentials the person controlled. Remove access at those services separately. Check whether shared work still runs under an appropriate owner.
4. Have a remaining member open the handover note and verify its sources. Decide separately what records must be retained or deleted.

## <a name="last-admin"></a>No administrator can sign in

**Hosted Brain:** use the operator's verified recovery channel. **Self-hosted Brain:** first confirm you're looking at the right instance and auth storage. Check other admins and synced passkeys. Do not delete the data directory or rerun setup over it.

Only the authorized operator should consider [passkey recovery](/docs/cli-reference#brain-auth-reset-passkeys). Stop the Brain, make a protected [full backup](/guides/self-hosting#back-up-and-recover-a-local-brain) and review the consequences first. That reset affects **everyone's** passkeys and sessions. Reinitializing access from configuration is a different operation, not a lost-device fix. After recovery, verify sign-in, roles and access to existing entries before reconnecting clients.
