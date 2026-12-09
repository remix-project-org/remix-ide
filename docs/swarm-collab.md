---
myst:
  html_meta:
    "description": "Edit a shared Remix Workspace with others in real time over Swarm. Buy a postage stamp, start a collaborative session, and invite collaborators."
    "keywords": "collaborative workspaces, real-time collaboration, swarm, swarm desktop, postage stamp, bzz, xbzz, remix ide"
---

# Collaborative Workspaces with Swarm

You can invite other people to a Workspace on Remix, allowing them to see and edit files on it in real-time. To keep a session private, you can run it over Swarm with no server in the middle.

This is useful for peer programming, debugging a contract with a teammate, or reviewing code together as you write it. Collaborators can also work in the same Workspace at different times, and anyone in a session can use RemixAI to update code, so your teammates can review and correct an agent's changes as they happen.

```{note}
Collaborative Workspaces are in beta, so for now they work best with just a few collaborators and small Workspaces.
```

## Set up Collaborative Workspaces on Remix

To start a collaborative session in Remix, first install and set up [Swarm Desktop](https://docs.ethswarm.org/docs/desktop/introduction/) on your machine. Only the person who starts the session needs Swarm Desktop and a postage stamp. If you're joining a session, skip to [Join a session](#join-a-session).

### Install Swarm Desktop

Swarm Desktop connects you to the Swarm network, which Remix uses for your session. It also holds the wallet you use to buy a postage stamp. To learn more about Swarm Desktop and postage stamps, see the [Swarm documentation](https://docs.ethswarm.org).

Once installed, Swarm Desktop opens a local page like this:

![Swarm Desktop home page](images/swarm-collab/swarm-desktop-home.png)

### Fund your wallet

Go to the **Account** page to set up your wallet. You can fund it with a gift code, xDAI, or a bank card:

![Swarm Desktop wallet setup page](images/swarm-collab/swarm-desktop-setup-wallet.png)

Postage stamps are paid for in xBZZ, so if you funded your wallet with xDAI, swap some of it for xBZZ before you buy a stamp. On the **Account** page, open **Top-up with cryptocurrencies**, select the **Swap xBZZ** tab, enter the amount of xDAI to swap, and click **Swap Now and Upgrade**. Keep at least 0.1 xDAI in your wallet to pay transaction fees.

![Swarm Desktop swap xDAI to xBZZ page](images/swarm-collab/swarm-desktop-swap-xbzz.png)

### Buy a postage stamp

Postage stamps are prepaid credits, funded with xBZZ tokens, that pay for storing your data on Swarm. You enter a stamp's batch ID when you start a session in Remix, and that stamp pays for any data the session stores on Swarm.

Swarm Desktop must be running as a light node before you can buy postage stamps. A new install runs as an ultra-light node, and **Swap Now and Upgrade** in the previous step switches it to a light node. To buy a stamp, go to **Account**, open **Stamps**, and click **Buy New Postage Stamp**.

Enter a **Batch name** and choose a **Batch size**. 4 GB is the smallest size on this page. For a smaller and cheaper stamp, click **Advanced mode** and set a lower **Depth**. Use the **Data persistence** slider to choose how many days your data stays on Swarm, then click **Buy New Stamp**.

You pay for each day of persistence, so choose the shortest time that covers your work. **1 day** suits a single coding session with humans or agents. Choose longer if you plan to work in the Workspace across several days.

![Swarm Desktop postage stamp purchase page](images/swarm-collab/swarm-desktop-postage-stamp.png)

```{note}
Buying a postage stamp might take a while.
```

Once you have your stamp, copy its batch ID from the stamp's details on the **Stamps** tab and move over to Remix.

![Swarm Desktop stamp details with the batch ID highlighted](images/swarm-collab/swarm-desktop-stamp-batch-id.png)

### Remix setup

On Remix, activate the "Collab" plugin from the Plugin Manager. This will bring up the **Share this workspace over Swarm** modal, where you enter your name and your stamp's batch ID to start a session. **Bee node URL** is already set to `http://localhost:1633`, and the stamp must be owned by that node.

![Remix Collab setup modal](images/swarm-collab/remix-collab-setup-modal.png)

Fill in the form. By default, your session uses **WebRTC via a signaling server**. To run it with no server in the middle, expand **Connection** and select **WebRTC signalled over Swarm (no server)** from the **Transport** dropdown.

![Remix Collab connection options](images/swarm-collab/remix-collab-connection-options.png)

Click **Start session**. Remix then opens another modal with your invite link. Click **Copy Invite** to copy the link, which has the room key in its URL, and send it to your collaborators. Anyone with the link can join the session and edit the Workspace, so share it privately and only with people you trust.

### Join a session

You can also join a session someone else started. In the **Share this workspace over Swarm** modal, select **Join a session**, paste the invite link you were sent or enter the room key and host address, add your name, and click **Start session**. You don't need Swarm Desktop or a postage stamp to join. The shared files open in their own Workspace, so your other Workspaces aren't affected.

![Remix Collab join session modal](images/swarm-collab/remix-collab-join-session.png)

## Working in a session

While a collaborator is connecting, a yellow dot appears next to their name. The dot turns green when the connection is ready.

When you open the same file, you each see a named cursor that shows where the other person is working. Everyone in the session can edit any file in the Workspace.

![Named cursor of a collaborator in the Remix editor](images/swarm-collab/remix-collab-named-cursor.png)

To leave a session, open the **Collab** panel and click **Leave session**.

