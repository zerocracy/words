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

For example, the [bug resolution rule] deducts half the anger level
  in points per day of delay, up to 20 points.
The final award for resolving a bug stays between 4 and 16 points.
In [this example], a 22-day delay cost 11 of the 12 base points.
The minimum added 3 points back, so the developer earned 4.

[bug resolution rule]: https://github.com/zerocracy/fbe/blob/master/assets/bylaws/resolved-bug-was-rewarded.fe.liquid
[this example]: https://github.com/zerocracy/fbe/issues/1119#issuecomment-7933614194

The higher the value of **paranoia**, the higher the quality bar, for example
  we demand shorter pull requests
  and
  allow less time to earn the bonus for fixing a bug quickly.

When you start a project, we suggest using higher values of love.
When the project is running at full speed, lower the love and increase the anger.
When it's in the maintenance phase, keep the love at the minimum and increase the paranoia.
