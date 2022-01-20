## Project

Before you start working on an Issue, please move the card in the [project page](https://github.com/akvo/rtmis/projects/1) to **in-progress**.

## Branch

We mainly use two branches: [main](branch) and [develop](branch). At the end of the day, latest code should always be merged to [develop](branch). Main branch is for test server, force merge and push only available for Admin.

*Note: For those who has access to Akvo DevOps Infra should be able to promoting main branch to production with a git tag, the command line will be available soon.*

## Commit

- Always include issue number to your commit message so we could always track the progress of assigned issue.
- Doing a commit and then pull while working in a team, always lead to merge conflicts. So make sure to `git pull` before made a commit.
- I did `git commit` and found that my local branch is not updated, how to justify it? If you merge your local branch into origin branch, there will be only a single commit reported on the origin branch you've merged even if your local branch has multiple commits, regardless of whether you use a plain `git pull` or `--squash merge`. You should always do `git pull --rebase` instead of `merge`.
------------------------
**View in Github Issue**

![Screen Shot 2022-01-20 at 21 31 06](https://user-images.githubusercontent.com/3245109/150360191-bd54dac2-0397-4d1c-9154-826e1e9b8e38.png)
------------------------
**View in Zulip**

![Screen Shot 2022-01-20 at 21 50 05](https://user-images.githubusercontent.com/3245109/150361954-fa4a2294-f0bd-4017-9fd1-440ba1998272.png)

## Why Build is Failed?

Becoming friends with your broken builds. So, your build fails… what exactly does that mean? You can always check the pipeline build from https://akvo.semaphoreci.com/projects/rtmis. Checking the job output should point you to a failing test. There are several reason:

- Build or Deploy code is error, DevOps to blame.
- [Network test](https://github.com/akvo/rtmis/blob/ba35dc4d0a9a633ac82c7a1c93325d8c8efe9e2f/ci/test/basic.sh#L24-L25) is error. Meaning that there are missing url or network / proxy is misconfigured.
- Backend or Frontend test is Failed
- Code Quality (Flake, ESLint or Prettier) warning

-----------------------

**Example Error**

![Screen Shot 2022-01-20 at 21 58 10](https://user-images.githubusercontent.com/3245109/150363511-e2508c60-b75c-4ca2-9628-a50df7a14cf0.png)

But Note that we shouldn't be afraid of this. We just need to fixed it together!