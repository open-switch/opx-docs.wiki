# OpenSwitch Contributor Guide
You've decided you'd like to contribute to the OpenSwitch project. This information describes how to setup an account and open your first review.

## Create your account
You need to log into Gerrit, then prepare your account to get ready to submit your first review!

### Log into Gerrit

**1**. Navigate to [Gerritt](https://review.openswitch.net/).

**2**. Click **Sign In** from the top right.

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
If you are working with multiple repositories and have cloned the code with `repo`, continue reading. If you have cloned a single repository using `git`, skip to the next section.

> **TIP**: Use `git commit -s` to sign your commits.

### Using repo

Prerequisite: [repo](https://source.android.com/setup/downloading#installing-repo)

After cloning the code with `repo init && repo sync`, you are ready to start working.

**1**. Enter the respository you want to work on, and run `repo start master`. Substitute `master` with the topic of your work (topic is normally just `master` or something like `documentation`).

**2**. After committing your changes, run `repo upload` to submit your changes. If successful, you will see a link to your review.

### Using Git

Prerequisite: [git-review](https://docs.openstack.org/infra/git-review/)

After closing the code with `git clone`, you are ready to start working.

**1**. Enter the repository you want to work on.

**2**. Initialize `git-review` by running `git review -s` (this step is only needed once).

**3**. After committing your changes, run `git review` to upload your changes. As with `repo`, you will see a link to your review.

## Working on a code review
After your review is uploaded, it's time to do the review part!

### Update review
- If someone suggests changes, **do not create a new commit** (this creates a new review)
- To update your review, amend the commit with `git commit --amend`
- When you run `git review` again, your existing review is updated with the new changes

### Review checks
For a review to be merged, three checks must pass.

1. **Code-Review** — A maintainer of the project must give your review a `Code-Review +2`

2. **Verified** — Automated tests must pass in order for Zuul (the job runner) to give your review a `Verified +2`

3. **Workflow** — You (the uploader) must check `Workflow +1` yourself. This indicates that you believe the review to be ready. You can give your review a `Workflow -1` to indicate your view is still in progress.

The `Code-Review` and `Verified` checks may show `+1` instead of +2`. If `Code-Review` shows `+1`, it indicates that someone outside of the maintainers' group has approved your review. If `Verified` shows `+1`, it indicates that your review has passed the initial tests. 

`Verified +2` will only appear after someone gives you a `Code-Review +2`.