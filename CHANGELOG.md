# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- `Platforms.LINKEDIN_PAGE`.
- `designs()` (`DesignsResource`) for the create suite: `list`, `create`, `get`, `update`,
  `delete`, `versions`, `restoreVersion`, `duplicate`, `export`, `bulk`, `posts`, `textToSlides`
  and `fromPost`, with `DesignParams` and the `Design`, `DesignVersion`, `DesignSaved`,
  `DesignDeleted`, `DesignExport`, `DesignPost` and `TextSlides` records. The design document is
  a `Map<String, Object>` passed through unchanged. `textToSlides` also needs `ai`.
- `fonts()` (`FontsResource`): `list`, `upload` from a `Path`, bytes or a `FileInput`, and
  `delete`, with `FontList`, `LibraryFont` and `UploadedFont`.
- `videoEdits()` (`VideoEditsResource`): `ops`, `list`, `create` and `get`, with `VideoEdit`,
  `VideoEditOp` and `VideoEditOperation`. A step that uses AI also needs `ai`.
- `media().generateAltText(mediaId)` (`AltText`) writes and saves alt text for one image. Needs
  `ai`.
- `posts().validateImport` and `posts().commitImport` gain overloads taking a `List<String>`
  of account ids or platform names, sent comma-separated and applied to every CSV row whose
  own `accounts` cell is empty.
- `inbox().repost`, `unrepost`, `bookmark` and `unbookmark` for X items, with `reposted`,
  `bookmarked`, `canRepost` and `canBookmark` on `InboxItem`. Need `inbox` and `publish`.
- `accounts().followXUser(accountId, userId)` and `unfollowXUser` (`XFollowResult`), and the X
  reads `getXPost(postId, accountId)` (`XPost`) and `searchXPosts(XSearchParams)` (`XSearchPage`,
  paged by `meta().nextToken()`). Follow needs `inbox` and `publish`; the reads need `inbox`.
- A 402 `platform_balance_spent` on any of these means X's own pay-per-use balance is spent, and
  a 409 `reconnect_required` means the X account was connected before the repost, bookmark and
  follow grants and has to be reconnected. Every call is an X API call metered to the workspace.
- `ads().sendPixelConversions(params, idempotencyKey)` sends Conversions API events with a
  required `Idempotency-Key`; a replay answers `ConversionUploadResult.replayed()` true.
  `ads().listConversionBatches` lists what was stored, with hashed identifiers only.
- Pixels: `ads().pixels`, `createPixel`, `pixel`, `updatePixel`, `sharePixel`, `pixelStats` and
  `eventMatchQuality`, with `AdPixel`, `AdPixelDetail`, `AdPixelStats` and `EventMatchQuality`.
- Custom conversions: `ads().customConversions`, `createCustomConversion`, `customConversion`,
  `updateCustomConversion` and `deleteCustomConversion`, with `CustomConversion` and
  `CustomConversionRule`.
- `UploadConversionsParams` events accept `eventId`, `actionSource`, `sourceUrl`, `externalId`,
  `clientIpAddress`, `clientUserAgent`, `clickId`, `browserId` and `contentIds` through `with`.
- `inbox().resolve(InboxResolveParams)` resolves every unanswered item of one type in bulk,
  optionally only on some accounts (`accountId`) or only items dated `before` an instant, and
  returns how many changed. Nothing reaches a platform. Needs `inbox`.
- `InboxListParams` and `InboxThreadParams` take `status` (`unanswered`, `replied`, `resolved`)
  and `since`, and `accountId` takes one or more ids (or `accountIds(List)`), sent comma-separated.

### Changed

- `ads().uploadConversions` returns `ConversionUploadResult` (`id`, `accepted`, `eventCount`,
  `replayed`) instead of the accepted count, and takes an optional `idempotencyKey`.

### Removed

- `InboxListParams` and `InboxThreadParams` drop `state`, `platform` and `q`, and `sort` no longer
  takes `unanswered`; the inbox list endpoints no longer read them. Filter by `status` and
  `accountId` instead.
- `blog()` (`BlogResource`) and the retired `/v1/blog/*` endpoints it wrapped (settings,
  website secret and test, destinations, keywords, articles), with `BlogParams`, every `Blog*`
  model and constant class, and `WebhookEvents.ARTICLE_PUBLISHED`. Articles are ordinary posts
  now; `blogs()` (remote articles on a connected site) is unchanged.
- `ads()` drops the endpoints the API no longer serves: the account tree (`accountTree`),
  campaign, ad set and network ad CRUD and duplication (`createCampaign`, `campaign`,
  `updateCampaign`, `deleteCampaign`, `duplicateCampaign`, and the `AdSet` and `NetworkAd`
  equivalents), creatives (`creatives`, `createCreative`, `creative`, `deleteCreative`), product
  catalogs with their products, feeds, feed uploads and product sets, and the Ad Library
  (`library`). Their models and params go with them (`AdAccountTree`, `AdCampaign`, `AdSet`,
  `NetworkAd`, `AdCreative`, `ProductCatalog`, `CatalogProduct`, `ProductFeed`, `ProductSet`,
  `AdLibraryPage`, `CreateAdCampaignParams`, `CreateAdCreativeParams`, `CatalogProductParams` and
  the rest). `create`, `boost`, `bulkSetStatus`, insights, audiences and lead forms are
  unchanged.
- `googleAds()` drops recommendations, the optimization score, keywords, keyword ideas and
  metrics, search terms, negative keyword lists, assets and Performance Max asset groups, with
  their `Google*` models and params. Bid strategies, the ad schedule, Local Services leads,
  conversions and `query` are unchanged.
- `AdProvider.capabilities()` no longer carries `creatives`, `catalogs`, `adLibrary` or
  `smartPlus`.

## [0.4.0] - 2026-10-18

### Added

- `queue()` for the posting queue: `listSlots`, `createSlot`, `updateSlot`, `deleteSlot`, `next` and
  `preview`, with the `QueueSlot`, `QueueSlotUpdate`, `QueueSlotDeleted` and `QueueSlotMove` records
  and the `QueueSlotParams` builder. `CreatePostParams.queue()` and `UpdatePostParams.queue()` send
  `schedule: queue`, which puts the post in the next free slot. Needs `posts`.
- `posts().unpublish` takes a live post down on every network and answers an `UnpublishResult`
  with one `Removal` per network. Needs `publish`.
- `connectSessions()`: `create` mints a hosted connect link for one of your own users and `get`
  reads the session, with the `ConnectSession` record and the `ConnectSessionParams` builder.
  Needs `accounts`.
- `webhooks().deliveries`, `delivery` and `redeliver`: the delivery log of an endpoint, one
  attempt, and sending an event again, with the `WebhookDelivery` record. Needs `webhooks`.
- `automations().versions`, `version` and `restoreVersion`: the saved graph history and a restore
  that writes a new version on top of it, with `AutomationVersion`, `AutomationVersionPage`,
  `AutomationGraph` and `AutomationRestore`. Needs `automations`.
- `logs().list` reads the request log, newest first, with `LogParams` filters and a `LogPage`
  carrying the cursor and the window summary. Needs `workspaces`.
- `analytics().inbox` answers the inbox aggregates as an `InboxAnalytics` record. Needs
  `analytics`.

### Changed

- The javadoc of every method that builds its path from a helper now names the API operation it
  wraps, so the operation list and the SDK can be checked against each other.

## [0.3.0] - 2026-10-18

### Added

- `blog().suggestSeeds(workspaceId[, seeds, prompt])` suggests about 10 search terms from the
  blog goal and topics (needs `ai`, 402 on an empty balance), and `blog().submitArticle` moves a
  draft, failed or rejected article to `in_review` (needs `posts`, 409 otherwise).
- `BlogSettings` gains `goal`, `focusTopics`, `avoidTopics` and `planRun` (`BlogPlanRun`:
  `status`, `error`, `added`, `finishedAt`); `BlogParams.Settings` gains `goal`, `focusTopics`
  and `avoidTopics`, with the `BlogGoal` constants. `BlogKeyword.fitReason` says why a keyword
  serves the goal.
- `BlogArticleStatus.IN_REVIEW`.
- `whatsapp()` for a WhatsApp Business connection: the business profile
  (`getProfile`, `updateProfile`, `requestDisplayName`, `setUsername`), message
  templates including the platform's own library (`listTemplates`,
  `createTemplate`, `importTemplate`, …), groups, blocking, commerce settings and
  flows (`createFlow`, `uploadFlowJson`, `publishFlow`, `listFlowResponses`, …),
  plus `getAccountEvents`. All need the `accounts` scope.
- `whatsapp().createSandboxSession` and `listSandboxSessions` invite a tester to
  the platform-owned WhatsApp test number. Inviting sends a template, so it needs
  the `publish` scope.
- `Platforms.WHATSAPP`.
- `blog()`: articles for a website. `getSettings`, `updateSettings`, `rotateWebsiteSecret`
  and `testWebsite`; `listKeywords`, `planKeywords`, `addKeyword`, `updateKeyword` and
  `deleteKeyword`; `listArticles`, `requestArticle`, `getArticle`, `updateArticle`,
  `regenerateArticle`, `publishArticle`, `rejectArticle` and `deleteArticle`, with the
  `BlogSettings`, `BlogKeyword`, `BlogArticle`, `BlogArticleFull` and `BlogArticleImage`
  records and the `BlogArticleStatus`, `BlogKeywordStatus` and `BlogTargetKind` constants.
  Reads need `posts`; planning, requesting and regenerating spend AI credits and need `ai`;
  publishing needs `publish`.
- `WebhookVerifier.verify` checks a delivery's signature over the raw bytes in constant time,
  preferring the timestamped `X-FoPost-Signature-256` within 300 seconds and falling back to
  `X-FoPost-Signature` when no timestamp is sent, then returns the parsed `WebhookEnvelope`.
  Also reachable as `webhooks().verify`. `WebhookEvents.ARTICLE_PUBLISHED` and the
  `BlogArticlePublished` record type its payload.
- `media().limits(workspaceId)` reads `GET /v1/media/limits` into `UploadLimits`: the account's
  largest file by any route (100 MB up to 2 connected accounts, 400 MB up to 7, 2 GB up to 15,
  5 GB beyond or with the Large Uploads add-on), the per-file multipart ceiling, the next tier,
  and the allowed types.
- `posts().create(params, files)` and `posts().update(id, params, files)` attach `FileInput`s to
  the first content block. Files within the multipart ceiling ride in one `multipart/form-data`
  request (`post` JSON field plus `files` parts); larger ones are uploaded directly and attached
  as media items before the usual JSON request. An update without new content reads the post
  first and appends to its first block.
- `FileInput` describes a file to upload from a `Path`, an `InputStream` with a known size, or a
  byte array. `media().uploadDirect(workspaceId, FileInput)` and `uploadDirect(PresignUploadParams,
  FileInput)` stream it to the upload URL rather than holding it in memory.
- `PresignUploadParams` takes `folderId`, `origin`, `brandRole`, `brandVoiceId` and
  `personConsent`; `PresignedUpload.maxFileBytes` reports the ceiling at reservation time.

- `InboxItem.moderationStatus` carries the platform's own state for a comment
  (`published`, `held`, `spam`, `rejected`), and `InboxAccount.reconnectRequired`
  flags an account connected before the inbox asked for a permission it needs.

- `broadcasts()`: one message into every conversation the workspace already has with a
  segment of its contacts. `list`, `get`, `create`, `update`, `delete`, `send`, `cancel`
  and `recipients`. Reading needs the `inbox` scope; `send` and `cancel` also need `publish`.
- `sequences()`: a series of messages on a delay. `list`, `get`, `create`, `update`,
  `delete`, `enroll`, `unenroll` and `enrollments`. `enroll` and `unenroll` need `publish`.
- Both honour each network's messaging window server-side. Messenger and Instagram take a
  business-initiated message only within 24 hours of the contact's last one, so recipients
  outside it come back `skipped` with `skip_reason` `window_closed` and nothing is
  attempted — the number sent is often lower than the audience.

- `contacts()`: the people behind the inbox. `list`, `get`, `create`, `update`, `delete`,
  `conversations` (the threads one person appears in), `importCsv`, and
  `listFields`/`createField`/`updateField`/`updateFieldOptions`/`deleteField` for the
  custom columns a workspace keeps. All need the `inbox` scope.
- `contacts().conversationAnalytics` reads `/v1/analytics/inbox/conversations`: volume and
  median reply time per thread. Needs the `analytics` scope.
- Meta messaging settings on `accounts()`: `getIceBreakers`, `setIceBreakers` and
  `deleteIceBreakers` (Facebook Pages and Instagram), plus `getPersistentMenu`,
  `setPersistentMenu`, `deletePersistentMenu`, `getGreeting`, `setGreeting` and
  `deleteGreeting` (Facebook Pages). A network without a field answers 400.
- `accounts().getWebhookSubscription` reports whether the network is still delivering events
  for an account, and `resubscribeWebhook` puts a lapsed subscription back.
- `inbox().passThreadControl`, `takeThreadControl` and `handover` move a Messenger thread
  between Meta apps (`inbox` scope, plus `publish`).
- `knowledge()`: the workspace knowledge base — `list`, `create` (plus the
  `createText`, `createUrl` and `createFile` shorthands), `update`, `delete`,
  `sync` and `search`, with the `KnowledgeSource` and `KnowledgeMatch` records.
  A source is an FAQ, a note, a URL on your own site or a plain-text/CSV media
  item; `search` returns the passages closest to a question, and is what grounds
  a drafted inbox reply in your own answers. Needs the `inbox` scope.
- `Platforms.SNAPCHAT`, included in `Platforms.ALL`.

- `accounts()`: `listSlackChannels`, `listSlackMembers`, `getSlackIdentity` and
  `updateSlackIdentity` (`UpdateSlackIdentityParams`) for a Slack account. A webhook-connected
  account answers 409 `webhook_connection`.

- `ads()`: the campaign tree and its objects, read live from Meta: `accountTree`, and
  create/get/update/delete/duplicate for campaigns, ad sets and network ads, plus `bulkSetStatus`.
  The writes need the `publish` scope as well as `ads`.
- `ads()`: `creatives`, `createCreative` (image, video or carousel), `creative`, `deleteCreative`;
  `audience`, `updateAudience`, `deleteAudience`, `addAudienceUsers`; `estimateReach`; `insights`
  and `adInsights` with an optional breakdown and daily timeline.
- `ads()`: `leadForm`, `archiveLeadForm`, the cursor-paged `leadsFeed`, and `leadPages`,
  `subscribeLeadPage`, `unsubscribeLeadPage`.
- `CreateAdParams.urlTags` and `Ad.Creative.urlTags`.

- `inbox()`: `like`, `unlike`, `pin`, `unpin`, `react`, `editComment`, `startConversation`
  (`StartConversationParams`), `setTyping`, and `reply` with `InboxReplyParams` for media and quick
  replies. All of them also need the `publish` scope, as does deleting our own reply.
- `InboxItem` gains `liked`, `pinned`, `reaction`, `editedAt` and the `canLike`, `canPin`,
  `canEdit`, `canReact`, `canSendMedia`, `canQuickReply` and `canPrivateReply` flags;
  `InboxAccount` gains `canStartConversation`.
- `validate` resource (`client.validate()`): `post`, `length` and `media` check a draft, a text
  length, or a media url against the platform rules without creating a post. Needs the `posts`
  scope.
- `accounts()`: `redditSubreddits`, `redditSubredditRules`, `redditFlairs` and
  `setRedditDefaultSubreddit` for a Reddit account, plus `validate().subreddit` to check a
  subreddit before publishing and `inbox().vote(itemId, direction)` with `up`, `down` or `none`
  to take an earlier vote back. A flair id is valid only in the subreddit it came from.
- `blogs` resource (`client.blogs()`): `listBlogs`, `listArticles`, `getArticle`, `createArticle`,
  `updateArticle`, `deleteArticle`, `listProducts` and `updateProduct` reach the blogs, articles
  and products a connected site already owns, addressed by the platform's own ids.
  `updateArticle` edits the live article in place. Reads need the `posts` scope; writes also
  need `publish`.

### Changed

- `blog()` matches the live API contract: the workspace travels as `workspace_id` on the query
  string, single objects are read bare and lists from `{data}`, and responses are read in
  snake_case. `BlogWebsiteTest.status` is now `httpStatus`, read from the API's `http_status`;
  a failed test still comes back with `ok` false rather than as an exception.
- `blog().planKeywords` no longer fills the calendar: results land as `suggested` keywords, and
  setting one to `planned` with `updateKeyword` picks it and gives it the next free date.
- `blog().publishArticle` and `publishAt` on `updateArticle` need an article in review (or
  already scheduled or failed); a draft answers 409 until it is submitted.
- `BlogSettings.reviewHoldDays` is now the number of days before its planned date that a picked
  keyword starts being written.
- Presign and direct upload accept sizes up to 5 GB; there is no 50 MB ceiling in the SDK.
- An oversize file is a `413` with code `file_too_large`. It surfaces as a `FoPostException`
  with `status()` 413 and `max_file_bytes`, `file_bytes` and `upgrade_url` on `body()`.
- Multipart bodies and direct uploads stream from their source. `HttpRequestData` gained
  `bodyStream` and `bodyLength` beside `body`; a custom `Transport` must send whichever is set.

### Removed

- **Breaking:** `BlogSettings.autoPublish` and `BlogParams.Settings.autoPublish(...)`. Every
  article now goes through `submitArticle` before it publishes.

## [0.2.0] - 2026-09-19

### Added

- `inbox` resource (`client.inbox()`): comments, mentions and direct messages, thread and
  conversation lists, unread count, mark read, refresh, update, reply, hide, unhide, delete, and
  the reply approval queue. Needs the `inbox` scope.
- `ads` resource (`client.ads()`): boosts, standalone ads, ad connections and sources, audiences,
  targeting search, lead forms and leads. Needs the `ads` scope; `boost`, `create`, `setStatus`
  and `delete` also need `publish`.

## [0.1.0] - 2026-08-30

### Added

- Initial release: `posts`, `accounts`, `workspaces`, `labels`, `webhooks`, `analytics`,
  `automations`, `media` and `ai` over `java.net.http`, with a 429 retry loop and a typed
  exception per error status.
