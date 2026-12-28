# Publisher operations

Identify the correct publisher and role with `list_games`. Read `get_game` and `get_game_images` for an existing listing. For a readiness review, report missing content, conflicting settings and unverified release behavior. Leave live state unchanged.

## Game release

- Check title, description, intended publisher, artwork, screenshot order, release client ID, privacy notices and public metric choices. Distinguish recommended improvements from blockers returned by the service.
- Use `create_game` for a requested draft. Assigning a private draft to a publisher shares it permanently with the team. Confirm the intended team if unclear.
- Use `update_game` for selected settings. Lists replace existing lists, so merge against fresh state. Read back edits.
- For `upload_game_image` use raw base64 PNG, JPEG or WebP up to 5 MiB and 25 megapixels. Check the ten-screenshot limit before appending. Covers have public URLs even for drafts. Obtain authorization for public exposure before uploading a cover.
- Publishing and unpublishing are separate owner/admin actions via `publish_game` and `unpublish_game`. Require explicit intent for the specific game and verify its resulting status. Never publish to enable a test.

## News

Draft copy locally for review. Resolve publisherId and use `list_blog_posts` to locate existing posts, passing next as before for pagination. For edits verify postId and preserve omitted fields.

Use `create_blog_post` only when publication is requested. Omitting publishDate on creation publishes immediately. A future YYYY-MM-DD schedules midnight in Europe/Berlin. Use a title up to 150 characters and body or HTML up to 5,000 visible characters. For `update_blog_post`, omitting publishDate keeps the existing date. Check the saved content and date. Verify the post before retrying a timed-out creation to prevent duplicates.
