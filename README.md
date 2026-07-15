# JS SEO Lab — Raw vs. Rendered HTML

Internal SCM training assessment. A fictional client page (Northline Precision)
that builds four critical SEO elements in JavaScript instead of shipping them
in the HTML. The trainee uses the View Page Source Chrome extension to find them.

| URL | Who it's for |
|---|---|
| `/` | **The assessment.** Send this link and nothing else. |
| `/answer-key.html` | Instructor only. Not linked from anywhere. |
| `/fixed/` | The same page built correctly. For the debrief. |

## The four planted issues

1. `<title>` ships as `Northline`, rewritten by JS. Meta description absent entirely.
2. `<h1 id="heroTitle">` is empty.
3. `<p id="heroIntro">` is empty.
4. `<div id="whyRoot">` is empty — one H2, three H3s, and all body copy injected from a JS array.

Everything else (canonical, JSON-LD, nav links, all three tab panels, FAQ, internal links)
is correct in the raw HTML on purpose. The cookie banner is the only decoy.
