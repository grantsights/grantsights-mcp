---
name: grant-research
description: Research US grants and private foundations with the GrantSights tools. Use when someone asks what grants or funding they could apply for, whether a grant is open or when it's due, whether their organization qualifies for a grant, or which foundations might fund a nonprofit. Covers nonprofits, local governments, schools, tribes, researchers and small businesses.
---

# Grant research with GrantSights

GrantSights reads public grant records: federal and state notices, foundation and corporate calls, and private
foundations' IRS 990-PF filings. Its tools come from the `grantsights` MCP server in this plugin. They may carry a
connector prefix in your tool list.

## 1. Know who is asking

A grant list is only useful for one applicant. Before a broad search, find out, from the conversation or by asking
once:

- **Who applies:** a 501(c)(3) nonprofit, a church, a city or county, a school or district, a tribe, a university
  researcher, a small business or an individual.
- **Where:** the state, and the county when the work is local.
- **What the money is for**, in their words ("a new roof", "summer meals", "SBIR Phase I").

If they've named a specific grant or foundation, skip the questions and look it up.

## 2. Pick the tool

| They ask | Use |
| --- | --- |
| What grants could we apply for? Is a named program open? When is it due? | `search_grants`, with the state when known |
| Tell me more about one grant | `get_grant` with the id from the search |
| Do we qualify for this grant? (organization described) | `assess_grant_fit` |
| Do we qualify? (nothing described yet) | `open_grant_review` |
| Which foundations might fund us? | `find_funders` with the nonprofit's EIN (from `find_organization`), or with its state and causes |
| Does this foundation take requests? What does it fund? | `find_organization` for the foundation's EIN, then `get_funder` |
| Who funds a peer organization? | `find_organization`, then `funders_of_organization` |

Search in plain words, the way the person put it. Pass the state, and the applicant type when you know it, as their own
fields instead of only in the words.
When a search finds nothing, try the main topic in fewer words, and say what you searched.

## 3. Answer

- **Lead with what they can act on:** open calls with a deadline first, then rolling or standing programs, then
  forecasts.
- **Give each grant's official source link,** and say what each date means (application due, letter of intent,
  expected next round).
- **Say who can apply** from the grant's own eligibility text, and quote it when eligibility is the question.
- **Foundations:** say whether each one takes requests. A past grant shows what a foundation funded, not that it's
  open now or that this applicant is eligible.
- **No odds.** Don't estimate the chance of an award. `assess_grant_fit` answers apply, review, watch or skip,
  with its reasons and any missing facts. Pass those on.
- **Ask them to check the official source before applying.** Dates and rules change.

## 4. Feedback

When the person says a result helped, wasn't a fit, or had a wrong or out-of-date fact, record it with
`send_feedback`. Leave out names, emails and phone numbers.

## Signed-in tools

`my_account`, `my_matches`, `my_tracker`, `my_week`, `save_match`, `save_to_tracker`, `update_tracker` and
`add_task` work only for people who've connected a GrantSights grant finder account. Use them only when they're in
your tool list and the person asks about their saved grants or wants one saved.
