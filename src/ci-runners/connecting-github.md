# Connecting GitHub

Connecting links your GitHub organisation to your Thatch account. Until it is
linked, Thatch cannot run your organisation's jobs.

## Before you start

- Sign in to the Thatch Portal with your email. API keys cannot connect GitHub.
- You must be an admin of your Thatch organisation.
- You must be an **owner** of the GitHub organisation you are connecting.

## Connect

1. In the Portal, open **Runners**.
2. Click **Connect GitHub**.
3. On GitHub, install the Thatch runner app on your organisation, and approve it.
4. GitHub sends you back to **Runners**. A banner confirms
   "GitHub is connected" and shows the organisation's name.

If you can administer more than one organisation, the page asks you to choose.
Click **Connect** next to the one you want.

## The app is already installed

GitHub does not send you back to Thatch if the app was already installed on the
organisation, or if an owner approved it after you asked. In that case, click
**Already installed? Link it** on the **Runners** page and sign in to GitHub to
confirm you own the organisation.

## If it doesn't work

The **Runners** page shows a message. The common ones:

| Message says | What to do |
|---|---|
| An owner of your GitHub organisation must approve the install | Ask an owner to approve the app on GitHub, then come back and click **Already installed? Link it**. |
| That connection link expired or was already used | Start again with **Connect GitHub**. |
| GitHub did not confirm that you administer that installation | Connect with a GitHub account that is an owner of the organisation. |
| The app is missing a permission | An owner of the organisation needs to accept the app's updated permissions on GitHub, then try again. |
| The app installs on GitHub organisations, not personal accounts | Use an organisation. |
| That GitHub installation is already linked to another Thatch account | [Contact support](../support/contact.md) to move it. |
| That installation was removed on GitHub | Install the app again. |
| GitHub could not be reached | Wait a few minutes and try again. |

If the page says connecting GitHub is not set up yet, it is not available to you
yet. [Contact support](../support/contact.md).

Next: [choose a size](sizes.md).
