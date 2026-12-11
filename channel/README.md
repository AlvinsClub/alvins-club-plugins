# Alvin's Club Channel

Decide what to post next from your own results, then publish with your approval: TikTok, Instagram, YouTube Shorts,
X, LinkedIn and Pinterest, right in Claude. Start by saying: "Connect my social accounts in Alvin's Club Channel."

## Install

Claude Code:

```bash
/plugin install alvins-club-channel --marketplace AlvinsClub/alvins-club-plugins
```

## What is in this plugin

- `.mcp.json`: the remote Channel connector, https://studio.alvinsclub.ai/channel/mcp (OAuth sign-in on
  studio.alvinsclub.ai; you can connect first and add your email later).
- `skills/get-started`: how Claude analyzes your history, drafts copy and publishes only after your approval.

It contains Markdown instructions and JSON configuration only: no local executables, hooks, install scripts or
package launchers, and no credentials.

## What the server's tools can change

Most tools only read. These tools of the hosted Channel server act on your accounts, and Claude calls them only after
you approve that exact action:

- **Publish and post:** `publish_channel_video`, `publish_provider_video`, `publish_managed_video`,
  `post_video_to_linkedin`, `create_linkedin_post`, `publish_facebook_page_post` and `publish_hashnode_article`
  publish posts, videos and articles to your connected TikTok, Instagram, YouTube, X, LinkedIn, Pinterest, Facebook
  Page and Hashnode accounts. `create_hashnode_draft` and `upload_linkedin_media` upload drafts and media to them.
- **Change or remove posts:** `edit_linkedin_post` edits a published LinkedIn post, `reschedule_channel_post` moves a
  scheduled post, `cancel_channel_post` cancels a scheduled post and `delete_linkedin_post` deletes a LinkedIn post.
- **Change access:** `connect_channel`, `connect_provider_channel` and `connect_linkedin` return a one-time link where
  you grant Channel access on the platform's own page; `disconnect_channel` and `disconnect_linkedin` remove that
  access.
- **Delete saved data:** `erase_channel_cycle` deletes a saved content experiment; `pause_channel_cycle` stops its
  automatic drafts.
- **Use paid allowance:** `draft_channel_copy`, `draft_channel_cycle`, `review_channel_video` and analysis with
  `include_ai=true` use your plan's daily writing allowance.
- **Payments:** no tool charges you. `get_plan_options` only returns a link to the plan page, where you see the price,
  accept the Terms and pay yourself.

## AI models used

Channel passes your requests to other AI models that write the result: captions and titles from
`draft_channel_copy`, the sampled-frame review from `review_channel_video`, and the interpretation added when you ask
for `include_ai=true`. These are written by Google Gemini and OpenAI GPT models, operated by Google and OpenAI and
accessed through Alvin's Club's own gateway, not by Claude. Treat their output as a draft to check. See the privacy
policy for the current list of AI providers.

## Data it sends

Tool calls send what the request needs to Channel's hosted service: the platforms you connect (through each
platform's own consent page and a one-time link), the account and post history you ask it to analyze, draft captions
and the exact posts you approve for publishing. Nothing is published without your explicit approval of that post.

- Documentation: https://studio.alvinsclub.ai/channel/mcp-guide
- Privacy policy: https://studio.alvinsclub.ai/privacy
- Terms: https://studio.alvinsclub.ai/terms
- Support: service@alvinsclub.ai

Alvin's Club is a brand of EchoooMall E-commerce Pte. Ltd., operated by FUTUREVERSE TECHNOLOGIES LLC under license.
