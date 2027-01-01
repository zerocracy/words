# What is L.A.P.?

The system of rewards and punishments is configured by three
  parameters: love (0..4), anger (0..4), and paranoia (1..4).

The higher the **love**, the more rewards we give for doing good, for example
  for fixing bugs,
  for resolving issues,
  and
  for reviewing pull requests.
If you want your team to move **faster** and deliver **more**, increase the love.

The higher the value of **anger**, the more severely we punish mistakes, for example
  for submitting too long pull requests,
  for taking too much time to resolve issues,
  and
  for opening a pull request from a branch whose name does not follow
  the [ticket-number convention](https://www.yegor256.com/2014/04/15/github-guidelines.html#2-branch).
If you want to discipline your team, increase the anger.

The higher the value of **paranoia**, the higher the quality bar, for example
  we expect pull requests within a narrower size range
  and
  allow less time to earn the bonus for fixing a bug quickly.

The [code contribution rule] counts additions plus deletions as hits of code.
At paranoia 2, the first size penalties apply below 20 or above 200 hits.
At paranoia 4, the range narrows to 40 through 100 hits.
A change with 20 additions and 10 deletions falls below the new minimum.
Consider the size of routine fixes before raising paranoia.

[code contribution rule]: https://github.com/zerocracy/fbe/blob/master/assets/bylaws/code-contribution-was-rewarded.fe.liquid

When you start a project, we suggest using higher values of love.
When the project is running at full speed, lower the love and increase the anger.
When it's in the maintenance phase, keep the love at the minimum and increase the paranoia.
