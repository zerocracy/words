# How It Works

No matter what development process your team uses—Kanban, Scrum,
  or Waterfall—manageability [depends][measure-or-not] on how [fairly]
  and objectively you **reward** your most productive programmers.
Zerocracy does exactly that: it [measures][zerocrat] each person's contribution
  according to predefined and configurable **bylaws**, eliminating favoritism,
  subjectivity, and [emotions].

Zerocracy is non-intrusive: it doesn't tell programmers
  what to do, when, or how.
Instead, it **observes** their actions and informs them when
  they [earn] or lose points.
Programmers can view their individual contribution statistics
  in an HTML summary updated every few hours:

[![vitals](https://raw.githubusercontent.com/zerocracy/sales-deck/refs/heads/master/vitals.png)][vitals]

They also receive notifications directly in their GitHub issues:

[![comment](https://raw.githubusercontent.com/zerocracy/sales-deck/refs/heads/master/comment.png)][reward]

As a manager, you can use the points earned by programmers
  to calculate their bonuses or even salaries.
Even if you don't, the **gamification** alone will significantly
  [improve][effect] team productivity and reduce turnover.

Here's how it works:

1. You create an [account][baza] and get a token.
1. You add the [example workflow][judges-action] to one of your repositories.
1. The judges collect activity from the repositories you list and
   save the results in a factbase file, such as `foo.fb`.
1. [Pages Action][pages-action] reads the same file and builds the
   team's report, `foo-vitals.html`.
1. The deployment step publishes the report to the `gh-pages` branch.
   Enable [GitHub Pages][github-pages] for that branch so the team can read it.

[Zerocrat][0crat] also informs programmers on GitHub when they [score].

By default, programmers only earn points through gamification.
But if you want them to get real cash as well,
  you can add funds to your account.
Zerocracy will then automatically convert their points into
  **payments**—transferred directly from your account to theirs, with no commission.

Ready to start?
Sign in to Zerocracy with GitHub, then open the [project form][cfp]
  and tell us about your project.
Still have questions? Read our [FAQ].

[measure-or-not]: https://www.yegor256.com/2020/06/23/individual-performance-metrics.html
[vitals]: https://www.eolang.org/zerocracy/objectionary-vitals.html
[reward]: https://github.com/objectionary/eo/pull/4552#issuecomment-3332086745
[baza]: https://www.zerocracy.com/dash
[cfp]: https://www.zerocracy.com/cfp
[judges-action]: https://github.com/zerocracy/judges-action
[pages-action]: https://github.com/zerocracy/pages-action
[github-pages]: https://pages.github.com/
[effect]: https://www.yegor256.com/2014/09/24/why-monetary-awards-dont-work.html
[0crat]: https://github.com/0crat
[emotions]: https://www.yegor256.com/2020/12/29/metric-for-emotions.html
[fairly]: https://www.yegor256.com/2019/01/22/10x-paychecks.html
[zerocrat]: https://www.yegor256.com/2018/03/21/zerocracy-announcement.html
[score]: https://www.yegor256.com/2017/11/28/microtasking.html
[earn]: https://www.zerocracy.com/how-to-earn
[FAQ]: https://www.zerocracy.com/faq
