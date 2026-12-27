You can now pass a pull request commit URL to the watch command, so watching and babysitting start only when your checkout resolves to that exact pull request and revision. Later commits on the same pull request are still followed as usual.

## 🚀 Features

### Targeted watch

Pass a pull request commit URL after `/pr watch` or `/pr watch --babysit` to check the pull request and initial head before starting. Later commits on that pull request remain eligible for feedback.

*By @behaghel in #16.*
