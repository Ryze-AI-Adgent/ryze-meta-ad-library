# Meta Ad Library by Ryze AI

See what your competitors run on Facebook and Instagram, and turn it into your own ideas. Your AI assistant searches the public Meta Ad Library by website, Facebook Page or keyword, groups the ads by idea, and shows you the messages, offers and formats each brand uses, how long the ads have been running, and what to test next. You do not need to connect an ad account.

Ryze AI is independent of Meta. Meta does not make, sponsor or endorse this plugin.

## What you can ask

- "What Facebook ads is brand.com running in Germany right now?"
- "Compare the offers of these three competitors in their Meta ads."
- "Which of their ads have been running for more than 90 days?"
- "What did this competitor launch in the last 30 days?"
- "Write three ad briefs for my brand, based on what lasts in this market."

## Skills

| Skill | What to ask | What you get |
|---|---|---|
| `ad-library-competitor-teardown` | "Break down this competitor's ads" | One brand's main ideas, offers, formats and landing pages, with the age of each ad |
| `ad-library-angle-map` | "What angles do my competitors use?" | A table of messages and offers across two to five brands, and where you could stand out |
| `ad-library-longevity-tracker` | "What changed since last month?" | Ads that were kept, launched or stopped, and a table to save for next time |
| `ad-library-creative-brief` | "Give me new ad ideas for Meta" | Three original briefs with opening lines, a storyboard and a simple test plan |

The library shows public ads and their dates. For ordinary ads it does not show spend, clicks or sales. A long-running ad is a hint that it works, not proof. These skills only read and write text. They do not create or change ads.

## What you need

- **For live data:** a Ryze AI account with an active plan or trial, and the website or Facebook Page id of each competitor. No ad account is needed. Connecting your own Meta Ads account is optional and only helps to compare with your own ads.
- **For files:** screenshots or a table of ad cards from the Meta Ad Library website, with the Library ID, start date, status, text and format of each ad.

## How it connects

The plugin includes one remote server, `https://tools.get-ryze.ai/mcp`, run by Ryze AI. When you first use live data, your AI assistant asks you to sign in to Ryze AI and choose a workspace. You never paste a password or API key into the chat. The assistant then sends requests to the server, and the server reads from the accounts you connected in Ryze AI.

## What the server can do

All Ryze AI plugins share one server, so it has more tools than this plugin needs. Your assistant can see them once you sign in. They work only on platforms you connected.

- **Read:** campaigns, spend and results from Google Ads, Meta Ads, Microsoft Ads, TikTok Ads and LinkedIn Ads; ads in the public Meta Ad Library; Google Analytics 4 and Search Console reports; Google Drive files and sheets; Shopify products, content and order totals; WordPress posts and pages.
- **Change ads:** turn campaigns, ad groups or ad sets, ads and keywords on or off, change budgets and keyword bids, add keywords, create and edit Google search ads, upload images to Google Ads, and apply or dismiss Google Ads recommendations.
- **Spend money:** turning on a campaign or raising a budget spends money on your ad account. The server can also launch, change, pause and resume campaigns that Ryze AI manages for you, which spend your ad budget and carry a Ryze AI fee.
- **Publish and edit content:** publish WordPress drafts and edit live WordPress posts and pages, edit Shopify product descriptions and article texts, edit the search title and description of Shopify products, collections, pages and articles, and submit a sitemap to Search Console.
- **Edit Google Drive files:** create Google Sheets and Docs, and add or replace content in them.
- **Delete:** delete or archive campaigns, ad groups or ad sets, and ads on Meta, TikTok and LinkedIn, remove Google Ads and Microsoft Ads keywords, remove images and texts from Google Ads asset groups, move WordPress posts and pages to the trash, and delete sitemaps and scheduled reports. Some of these cannot be undone.
- **Send and schedule:** create scheduled tasks that Ryze AI runs on its own and emails the result, and send feedback to the Ryze AI team.
- **Change access:** create a one-time link that connects another platform to your workspace.

It has no tools that control a web browser.

## Stay in control

The skills tell the assistant to read first, show you every change with its old and new value, and wait for your yes. That is an instruction, not a technical lock. You can also:

- open the connector settings in your AI app and, where the app allows it, block the tools you do not want or require a confirmation before they run;
- connect only the platforms you need;
- work from files and not sign in at all.

## Privacy and support

The plugin itself has no scripts, no hooks and no tracking, and it stores nothing. With live data, Ryze AI handles your data under its [privacy policy](https://www.get-ryze.ai/privacy) and [terms](https://www.get-ryze.ai/terms-of-use). For help, go to https://help.get-ryze.ai/.

## License

MIT. See the LICENSE file.
