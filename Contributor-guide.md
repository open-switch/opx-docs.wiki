# OpenSwitch Contributor Guide
You've decided you'd like to contribute to the OpenSwitch project. This information describes how to setup an account and open your first view.

## Create your account
You need to log into Gerrit, then prepare your account to get ready to submit your first review!

### Log into Gerrit

**1**. Navigate to [Gerritt](https://review.openswitch.net/).

**2**. Click **Sign In** in the top right.

**3**. Follow the prompts to sign in with your GitHub account (if you don't have one already, you'll need to create a GitHub account).

Once you sign in, you should be back at the Gerrit homepage and see your name in the top right. Let's prepare your account next.

### Prepare your account

**1**. Click on your name in the top right, then select **Settings**.

**2**. Select **Contact Information** from the left side.

**3**. Click **Register New Email** and follow the prompts to add your email. If the link in the email does not work, manually copy and paste the email.

**4**. Select **SSH Public Keys** from the left side.

**5**. Click **Add Key...** and paste your public SSH key. If you are unsure how to add your publish SSH key, click **How to Generate an SSH Key** for help.

**6**. Select **Agreements** from the left side.

**7**. Click **New Contributor Agreement**, **DCO**, type **I AGREE** in the text box, then click **Submit**.

**8**. Open `~/.gitconfig` on your machine, then add your username information (substituting `me` with your GitHub username).

    [review "review.openswitch.net"]
      username = me

Congratulations! You are now ready to submit your first review!

## Open your first review